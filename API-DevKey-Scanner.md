# DevKey Scanner | API reference

Line-based duplicate devKey detection and reporting.

**Source version:** `@nest-infra/exception@0.1.2`. 6 exported names. Import from the package root. The signatures are extracted from its actual compiled declarations, not hand-written approximations. Private implementation members are omitted; protected extension points remain. The blocks are reference signatures, not standalone programs.

[API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## Symbols

- [DevKeyEntry](#devkeyentry) (interface)
- [DuplicateResults](#duplicateresults) (interface)
- [findDuplicateDevKeys](#findduplicatedevkeys) (function)
- [findDuplicateDevKeysInDirectory](#findduplicatedevkeysindirectory) (function)
- [formatDuplicateResults](#formatduplicateresults) (function)
- [searchDevKeysInDirectory](#searchdevkeysindirectory) (function)

## DevKeyEntry

TypeScript contract used by find-duplicate-dev-keys.util. Import as a type when no runtime value is needed.

```ts
export interface DevKeyEntry {
    devKey: string;
    file: string;
    line: string;
}
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/find-duplicate-dev-keys.util.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## DuplicateResults

TypeScript contract used by find-duplicate-dev-keys.util. Import as a type when no runtime value is needed.

```ts
export interface DuplicateResults {
    duplicates: string[];
    devKeyMap: Record<string, DevKeyEntry[]>;
}
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/find-duplicate-dev-keys.util.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## findDuplicateDevKeys

Groups scanner entries by textual devKey and reports duplicates.

```ts
export declare function findDuplicateDevKeys(allDevKeys: DevKeyEntry[]): DuplicateResults;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/find-duplicate-dev-keys.util.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## findDuplicateDevKeysInDirectory

Export from find-duplicate-dev-keys.util. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare function findDuplicateDevKeysInDirectory(baseDir?: string): string;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/find-duplicate-dev-keys.util.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## formatDuplicateResults

Export from find-duplicate-dev-keys.util. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare function formatDuplicateResults(duplicateResults: DuplicateResults): string;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/find-duplicate-dev-keys.util.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## searchDevKeysInDirectory

Scans TypeScript source lines for enum-member devKey usages, excluding test/build/dependency directories. Does not resolve aliases or literal strings.

```ts
export declare function searchDevKeysInDirectory(dir: string): DevKeyEntry[];
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/find-duplicate-dev-keys.util.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)
