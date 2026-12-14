# Exceptions and Codes | API reference

Base exception contract, error definitions, trace resolver and duplicate logging markers.

**Source version:** `@nest-infra/exception@0.1.2`. 14 exported names. Import from the package root. The signatures are extracted from its actual compiled declarations, not hand-written approximations. Private implementation members are omitted; protected extension points remain. The blocks are reference signatures, not standalone programs.

[API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## Symbols

- [assertUniqueErrorCodeDefinitions](#assertuniqueerrorcodedefinitions) (function)
- [BaseException](#baseexception) (class)
- [BaseExceptionOptions](#baseexceptionoptions) (interface)
- [configureExceptionTraceIdResolver](#configureexceptiontraceidresolver) (function)
- [defineErrorCodes](#defineerrorcodes) (function)
- [DevKey](#devkey) (type)
- [ErrorCodeDefinition](#errorcodedefinition) (interface)
- [ErrorCodeMap](#errorcodemap) (type)
- [ExceptionResponse](#exceptionresponse) (interface)
- [isErrorLogged](#iserrorlogged) (function)
- [markErrorLogged](#markerrorlogged) (function)
- [NestInfraBaseException](#nestinfrabaseexception) (class)
- [NestInfraValidationException](#nestinfravalidationexception) (class)
- [TraceIdResolver](#traceidresolver) (type)

## assertUniqueErrorCodeDefinitions

Checks actual string enum values across all supplied groups. Throws for collisions; call with the complete application catalog.

```ts
export declare function assertUniqueErrorCodeDefinitions(groups: Record<string, Record<string, string>>): void;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/error-code.types.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## BaseException

Compatibility alias for NestInfraBaseException; use the canonical name in new applications.

Alias of `NestInfraBaseException`.

```ts
export declare class NestInfraBaseException<TKey extends DevKey = DevKey> extends HttpException {
    readonly traceId: string;
    constructor({ message, httpStatus, devKey, data, propertyKey, traceId }: BaseExceptionOptions<TKey>);
}
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/base.exception.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## BaseExceptionOptions

Configuration contract for BaseException. Optional fields are marked with ?; the runtime guide covers defaults and validation.

```ts
export interface BaseExceptionOptions<TKey extends DevKey = DevKey> {
    message: string;
    httpStatus: HttpStatus;
    devKey: TKey;
    data?: object;
    propertyKey?: string;
    traceId?: string;
}
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/error-code.types.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## configureExceptionTraceIdResolver

Registers the process-wide trace-id lookup used at exception construction. Set once; return the active request correlation ID or undefined.

```ts
export declare function configureExceptionTraceIdResolver(resolver: TraceIdResolver): void;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/base.exception.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## defineErrorCodes

Preserves the inferred error-map keys while enforcing the ErrorCodeDefinition shape at compile time. Does not scan or register codes.

```ts
export declare function defineErrorCodes<T extends ErrorCodeMap>(codes: T): T;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/error-code.types.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## DevKey

TypeScript contract used by error-code.types. Import as a type when no runtime value is needed.

```ts
export type DevKey = string;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/error-code.types.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## ErrorCodeDefinition

TypeScript contract used by error-code.types. Import as a type when no runtime value is needed.

```ts
export interface ErrorCodeDefinition {
    message: string;
    status: HttpStatus;
}
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/error-code.types.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## ErrorCodeMap

TypeScript contract used by error-code.types. Import as a type when no runtime value is needed.

```ts
export type ErrorCodeMap<TKey extends DevKey = DevKey> = Record<TKey, ErrorCodeDefinition>;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/error-code.types.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## ExceptionResponse

Result contract returned by the corresponding operation.

```ts
export interface ExceptionResponse<TKey extends DevKey = DevKey> {
    statusCode: HttpStatus;
    httpStatus: string;
    message: string;
    devKey: TKey;
    traceId: string;
    propertyKey?: string;
    details?: object;
}
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/error-code.types.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## isErrorLogged

Checks the shared logging marker, not whether the sink actually persisted a record.

```ts
export declare function isErrorLogged(error: unknown): boolean;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/error-logged.marker.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## markErrorLogged

Marks an extensible error object with a non-enumerable shared symbol. Does not log anything itself.

```ts
export declare function markErrorLogged(error: unknown): void;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/error-logged.marker.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## NestInfraBaseException

Constructs a Nest HttpException with a stable devKey and structured public response. Explicit traceId takes precedence over the configured resolver, then UUID fallback. Details are public; pass only safe data.

```ts
export declare class NestInfraBaseException<TKey extends DevKey = DevKey> extends HttpException {
    readonly traceId: string;
    constructor({ message, httpStatus, devKey, data, propertyKey, traceId }: BaseExceptionOptions<TKey>);
}
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/base.exception.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## NestInfraValidationException

Convenience exception for validation failures. Used by consumer validation pipes; does not install a pipe.

```ts
export declare class NestInfraValidationException<TKey extends DevKey = DevKey> extends NestInfraBaseException<TKey> {
    constructor(args: {
        message: string;
        devKey: TKey;
        propertyKey: string;
    });
}
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/validation.exception.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## TraceIdResolver

TypeScript contract used by base.exception. Import as a type when no runtime value is needed.

```ts
export type TraceIdResolver = () => string | undefined;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/base.exception.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)
