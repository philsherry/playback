# Tests for `scripts/setup/sync-voices.cjs`

**Date:** 2026-04-14  
**Status:** Ready to implement  

---

## Context

`sync-voices.cjs` runs on every `npm run setup` for every user. It merges new
voice entries from `voices.example.yaml` into the user's XDG catalogue.
Regressions here silently break voice discovery for all consumers, so it
warrants proper test coverage despite being a setup script.

The script is CJS and can't use Vitest directly. Tests should spawn it as a
child process using `execFileSync('node', [scriptPath, cataloguePath])` with
temporary files, so the real script runs end-to-end rather than testing
extracted internals.

---

## Test file

`src/scripts/sync-voices.test.ts` (or `scripts/setup/sync-voices.test.ts` —
check where Vitest's glob picks up; `vitest.config.ts` currently covers
`src/**/*.test.ts` only, so either add the scripts path or put it in `src/`).

**Recommended:** add `scripts/**/*.test.ts` to the Vitest include list in
`vitest.config.ts`, and put the test at `scripts/setup/sync-voices.test.ts`.

---

## Helpers needed

```typescript
import { execFileSync } from 'node:child_process';
import { mkdtempSync, writeFileSync, readFileSync, rmSync } from 'node:fs';
import { tmpdir } from 'node:os';
import { join } from 'node:path';

const scriptPath = new URL('../../scripts/setup/sync-voices.cjs', import.meta.url).pathname;

function run(catalogueContent: string): { stdout: string; catalogue: string } {
  const dir = mkdtempSync(join(tmpdir(), 'playback-sync-test-'));
  const cataloguePath = join(dir, 'voices.yaml');
  writeFileSync(cataloguePath, catalogueContent, 'utf8');
  try {
    const stdout = execFileSync('node', [scriptPath, cataloguePath], {
      encoding: 'utf8',
    });
    const catalogue = readFileSync(cataloguePath, 'utf8');
    return { stdout, catalogue };
  } finally {
    rmSync(dir, { recursive: true });
  }
}
```

Note: the script reads `voices.example.yaml` relative to `__dirname`
(`scripts/setup/../../voices.example.yaml`). Tests use the real example file —
no mocking needed, and the tests stay honest about what ships.

---

## Test cases

### No-op when all example keys are present

Catalogue already contains every key from `voices.example.yaml`. Script should
print nothing to stdout and leave the file byte-for-byte unchanged.

```typescript
it('prints nothing and leaves the file unchanged when all example keys are present', () => {
  // Build a catalogue that has all current example keys.
  // Read voices.example.yaml, parse keys, construct a minimal catalogue.
  const { stdout, catalogue } = run(minimalCatalogueWithAllKeys);
  expect(stdout).toBe('');
  expect(catalogue).toBe(minimalCatalogueWithAllKeys);
});
```

### Appends a missing key

Catalogue is missing `aru_09`. Script should append the entry and print `aru_09`
to stdout.

```typescript
it('appends a missing voice entry and prints its key to stdout', () => {
  const { stdout, catalogue } = run(catalogueWithoutAru);
  expect(stdout.trim()).toBe('aru_09');
  expect(catalogue).toContain('aru_09:');
  expect(catalogue).toContain('speaker: 4');
});
```

### Includes preceding comments with the appended entry

The `aru_09` block in `voices.example.yaml` has `## ` comment lines above it.
They should appear in the appended text.

```typescript
it('includes preceding ## comment lines when appending an entry', () => {
  const { catalogue } = run(catalogueWithoutAru);
  expect(catalogue).toContain('## Multi-speaker example');
});
```

### Does not modify existing entries

Catalogue has all four original voices. After a sync that adds `aru_09`, the
original entries should be byte-for-byte unchanged.

```typescript
it('does not modify existing entries', () => {
  const original = catalogueWithoutAru;
  const { catalogue } = run(original);
  expect(catalogue.startsWith(original.trimEnd())).toBe(true);
});
```

### Handles a catalogue that doesn't end with a newline

Script should add one before appending so the result is valid YAML.

```typescript
it('adds a newline before appending when the file has no trailing newline', () => {
  const noTrailingNewline = catalogueWithoutAru.trimEnd();
  const { catalogue } = run(noTrailingNewline);
  // The appended block should still be correctly separated.
  expect(catalogue).toContain('\n  aru_09:');
});
```

### Exits 0 and prints nothing when called with no arguments

Script should not crash if called without a catalogue path argument.

```typescript
it('exits 0 when called with no catalogue path argument', () => {
  expect(() =>
    execFileSync('node', [scriptPath], { encoding: 'utf8' })
  ).not.toThrow();
});
```

### Exits 0 when the catalogue path does not exist

```typescript
it('exits 0 when the catalogue path does not exist', () => {
  expect(() =>
    execFileSync('node', [scriptPath, '/tmp/does-not-exist-voices.yaml'], {
      encoding: 'utf8',
    })
  ).not.toThrow();
});
```

---

## vitest.config.ts change needed

```typescript
// Add scripts/**/*.test.ts to the include list:
include: ['src/**/*.test.ts', 'scripts/**/*.test.ts'],
```

---

## Fixtures

Rather than hardcoding YAML strings inline, derive fixtures at test runtime:

- **`allKeysPresent`** — read the real `voices.example.yaml`, use it verbatim
  (it already has all keys)
- **`withoutAru`** — strip the `aru_09` block from the example (or build a
  minimal catalogue with only the four original voices)

This keeps the tests honest: if a new voice is added to `voices.example.yaml`,
the "all keys present" test automatically covers it without manual updates.
