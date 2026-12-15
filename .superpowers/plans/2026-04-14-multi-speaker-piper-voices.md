# playback — Multi-speaker piper voice support

> **Motivation:** `playback-social` needs `en_GB-semaine-medium` (obaidah speaker) for
> Marvin's narration voice. The current piper runner only supports single-speaker models.
> This plan adds optional `speaker` support across the voice catalogue.

**Spec:** Add an optional `speaker` field to `VoiceEntry`. When set, pass `--speaker <id>`
to piper at synthesis time. No breaking changes — existing single-speaker voices are unaffected.

**Scope:** This repo (`playback`) adds the generic capability only. All semaine-specific
entries (`voices.yaml`, `VOICE_CONFIG` tuning) live in `playback-social`. Adding
consumer-specific voices here would bloat the core package.

**Files touched:**
- `src/voices.ts` — add `speaker?: number` to `VoiceEntry`; add `getVoiceSpeaker()` helper
- `src/runner/piper.ts` — pass `--speaker` to piper when speaker is set; add fallback default to `VOICE_CONFIG` lookup

---

## Task 1: Extend `VoiceEntry` and add `getVoiceSpeaker()`

**File:** `src/voices.ts`

- [ ] **Step 1: Add `speaker` to `VoiceEntry`**

```typescript
export interface VoiceEntry {
  gender: string;
  locale: string;
  model: string;
  quality: string;
  url: string;
  /** Speaker ID for multi-speaker models (passed as piper --speaker). Omit for single-speaker models. */
  speaker?: number;
}
```

- [ ] **Step 2: Add `getVoiceSpeaker()` helper**

After `getVoiceModel()`, add:

```typescript
/**
 * Returns the speaker ID for a given voice identifier, or undefined for
 * single-speaker models.
 * @param voiceId - Voice identifier from the catalogue.
 * @returns Speaker ID, or undefined.
 * @throws {Error} If the voice is not in the catalogue.
 */
export function getVoiceSpeaker(voiceId: string): number | undefined {
  const entry = loadVoiceCatalogue()[voiceId];
  if (!entry) {
    throw new Error(`Unknown voice "${voiceId}". Available: ${getVoiceIds().join(', ')}`);
  }
  return entry.speaker;
}
```

- [ ] **Step 3: Run tests**

```sh
npm run test:ts -- --reporter=verbose src/voices.test.ts
npm run typecheck
```

---

## Task 2: Pass `--speaker` in the piper runner

**File:** `src/runner/piper.ts`

- [ ] **Step 1: Import `getVoiceSpeaker`**

```typescript
import { getVoiceModel, getVoiceSpeaker } from '../voices';
```

- [ ] **Step 2: Add `speakerId` parameter to `synthesise()`**

```typescript
function synthesise(
  text: string,
  modelPath: string,
  outputFile: string,
  noiseScale: number,
  noiseW: number,
  lengthScale: number,
  speakerId?: number,   // ← add this
): Promise<void> {
```

- [ ] **Step 3: Conditionally append `--speaker` to the piper args**

Inside `synthesise()`, after the existing flags:

```typescript
const piperArgs = [
  '--model', modelPath,
  '--output_file', outputFile,
  '--noise_scale', String(noiseScale),
  '--noise_w', String(noiseW),
  '--length_scale', String(lengthScale),
];

if (speakerId !== undefined) {
  piperArgs.push('--speaker', String(speakerId));
}

const child = spawn('piper', piperArgs, { stdio: ['pipe', 'inherit', 'pipe'] });
```

- [ ] **Step 4: Add fallback default to `VOICE_CONFIG` lookup in `runPiper()`**

The current lookup crashes with `undefined` destructuring for any voice not listed in
`VOICE_CONFIG`. Replace the bare lookup with a fallback so consumer-defined voices
(e.g. semaine speakers in `playback-social`) work without this repo needing to enumerate them:

```typescript
const DEFAULT_SYNTH_CONFIG: VoiceSynthConfig = { lengthScale: 1.0, noiseScale: 0.1, noiseW: 0.6 };
const { lengthScale, noiseScale, noiseW } = VOICE_CONFIG[voice] ?? DEFAULT_SYNTH_CONFIG;
```

- [ ] **Step 5: Resolve speaker in `runPiper()` and thread through**

```typescript
const speakerId = getVoiceSpeaker(voice);
// ...
await synthesise(
  applySubstitutions(segment.text),
  modelPath,
  audioFile,
  noiseScale,
  noiseW,
  lengthScale,
  speakerId,   // ← add
);
```

- [ ] **Step 6: Run tests**

```sh
npm run test:ts -- --reporter=verbose src/runner/piper.test.ts
npm run typecheck
npm run lint
```

---

## What goes in `playback-social` (not here)

- `voices.yaml` entries for `semaine_obaidah`, `semaine_poppy`, `semaine_spike`, `semaine_prudence`
- `VOICE_CONFIG` tuning overrides for semaine voices (if the fallback defaults aren't good enough after listening)
- Smoke test: synthesise each semaine speaker and verify obaidah is the right voice for Marvin

---

## Self-review

| Requirement | Task |
| --- | --- |
| `speaker` field in `VoiceEntry` | Task 1 |
| `getVoiceSpeaker()` helper | Task 1 |
| `--speaker` passed to piper | Task 2 |
| Single-speaker voices unaffected | Task 2 (field is optional; fallback default preserves existing behaviour) |
| Unknown voices don't crash piper runner | Task 2 (fallback default) |
| Semaine entries kept out of core | Out of scope — lives in `playback-social` |

**No breaking changes.** Existing voices have no `speaker` field; `getVoiceSpeaker()`
returns `undefined`; `synthesise()` omits `--speaker` when `speakerId` is undefined.
The `VOICE_CONFIG` fallback is additive — existing entries are unaffected.
