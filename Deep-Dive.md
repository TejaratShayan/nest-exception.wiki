# Exception architecture and execution internals

## 1. Runtime layers

The library has four distinct responsibilities: structured exceptions, localized DTO decorators, dynamic validation, and source-derived error documentation. They can be used independently. There is no global HTTP filter installed by importing the package.

```mermaid
flowchart TD
  A[Incoming DTO] --> B[Host ValidationPipe]
  B --> C[class-validator rules]
  C --> D{Valid?}
  D -->|No| E[Host exception factory]
  D -->|Yes| F[Application use case]
  F --> G[Typed error code and definition]
  E --> H[NestInfraBaseException]
  G --> H
  H --> I[Host REST or GraphQL error boundary]
```

The source analyzer is a separate build-time process. It inspects TypeScript source and emits operation metadata; it never replaces runtime validation.

## 2. Exception construction

NestInfraBaseException accepts message, httpStatus and devKey. propertyKey, data and traceId are optional. The response object has statusCode (numeric), httpStatus (enum name), message, devKey and traceId. A truthy propertyKey is included, and data becomes details. It extends Nest HttpException and provides its own readonly traceId.

Trace selection is **explicit traceId, then configured resolver, then UUID**. The resolver is process-wide. Set it once during bootstrap. The library does not validate its return value or catch a throwing resolver; use a reliable request-context getter. An explicitly supplied empty string is not replaced by UUID because selection is nullish rather than truthy.

NestInfraValidationException takes message, devKey and propertyKey and always sets HTTP 400. BaseException is an alias, not a second implementation.

The public devKey is a stable contract, independent of translated messages and HTTP transport. Type ErrorCodeMap maps each key to message and HTTP status. defineErrorCodes preserves the inferred types; assertUniqueErrorCodeDefinitions checks duplicate *values* across supplied enum groups. The latter is not an automatic registry or source scan. Pass the entire application's enum set at a single validation point.

## 3. DTO decorators and option precedence

DTO decorators generally wrap class-validator, set a localized message and attach devKey under validation context. The caller owns DTO transformation, optionality, nested validation and error aggregation. For example, a string validator does not itself trim or make a property required. A missing input is not the same as a malformed input.

For most Fa decorators, ValidationOptions are spread after the generated context and message; caller-supplied options may override them, including the complete context object. Keep devKey in the final context when supplying a custom options.context. Inspect the specific factory's signature and implementation: IsSlug is a different factory accepting ValidationOptions directly.

IsSlug accepts ASCII alphanumeric segments separated by single hyphens or underscores. It does not accept a leading separator, trailing separator, adjacent separators, spaces or non-ASCII letters. It allows uppercase. The identity-related decorators check local format/checksum rules; never treat those checks as proof of identity. The national ID decorator handles both 10-character personal and 11-character business forms. Require numeric-string input separately if your domain needs strict character enforcement. Validate actual business ownership through an authorized data source.

See the [DTO decorator reference](API-DTO-Decorators) for every factory's exact argument object.

## 4. Dynamic validation

ValidationModule creates the built-in adapters and registers them with ValidatorRegistry in its constructor. The registry's key is ValidatorType. Register replaces a previous entry at the same key; resolve throws on a missing adapter. The public builder accepts target, propertyKey, a list of typed definitions and a base context. It resolves each adapter, shallow-merges the base context and per-rule context, creates the decorator and applies it to the target.

A runtime DTO class must be stable for the lifetime of its metadata. Construct it once per trusted schema definition, and never append decorators repeatedly on each incoming request. Define distinct devKeys for different error meanings. Registry adapters use the declared ValidatorOptionsMap; for example enumObj, RegExp pattern, min/max length or numeric minValue/maxValue.

### Direct field checking is a separate API

FieldValidatorService.validate returns a result rather than throwing. It handles only these cases explicitly:

| ValidatorType | Direct-service rule |
|---|---|
| IS_NOT_EMPTY | Rejects null, undefined or trimmed empty String(value). |
| IS_STRING | typeof string. |
| IS_NATIONAL_CODE / IS_NATIONAL_ID | Personal ten-character checksum, rejecting repeated-digit strings. |
| IS_BUSINESS_NATIONAL_CODE | Eleven-character checksum. |
| IS_IRAN_MOBILE | 09 followed by nine ASCII digits. |
| IS_ENUM | Membership in options.enumValues; missing/non-array enumValues passes. |
| IS_NUMBER | Number and not NaN; not a finite-number guarantee. |
| IS_BOOLEAN | Boolean type. |
| IS_DATE | Valid Date or YYYY-MM-DD string accepted by Date parsing. |
| MAX_LENGTH / MIN_LENGTH | String length against options.max / options.min. |
| MATCHES | Constructs RegExp from options.pattern; malformed regex can throw. |
| IS_EMAIL / IS_UUID | Simple format regex checks. |

**All other types return valid=true with an empty message.** Do not use this service to enforce unknown rules, and do not assume semantic parity with the decorators. For example its IS_NATIONAL_ID is personal-code-only, IS_DATE accepts a date string, and enumValues differs from the builder's enumObj. Validate direct-service options before invoking it. Prefer DTO decorators or the registered adapters for complete application validation.

## 5. Duplicate-key checking

Two mechanisms are intentionally separate:

- Runtime enum-value uniqueness detects conflicting actual code values.
- searchDevKeysInDirectory walks TypeScript files and matches a single-line enum-member devKey usage. It skips test, __tests__, node_modules, dist, .git and spec/test files. Comments and a member named devKey are ignored.

The scanner groups textual matches, not resolved values, so it cannot understand aliased enums, computed expressions, quoted literal values or multiline assignments. The CLI accepts one or more directories (default src), prints results and exits 1 on a duplicate or failure. Do not equate this with a security scanner or a comprehensive compiler analysis.

## 6. Operation error catalog

The source analyzer constructs a TypeScript program from the consuming project and follows supported route/resolver conventions and reachable declarations. Its output has three maps: codes (message and status, nullable when unknown), rest (Controller.handler, method, path and codes), graphql (operation name, Query/Mutation, handler and codes).

Generate at build time, commit the artifact and run --check in CI. Review dynamic dispatch, guards, workflow registration, custom decorators and errors thrown through opaque libraries manually. The analyzer is convention-based, not a proof of all possible runtime failures.

The loader accepts explicit candidate paths. It returns an empty catalog when it cannot read a valid catalog. Pass a known deployed path and validate the generated artifact during build/deployment instead of silently publishing empty docs.

The Swagger helper matches conventional Nest operationIds and mutates the known route responses. It uses the legacy wrapped GatewayErrorResponse schema. **This is not the same as the raw exception response.** Only use it without modification if your application filter actually returns the documented wrapper. GraphQL helpers append error tables to Query/Mutation descriptions and can enrich federation SDL. They do not determine Apollo's runtime error extension format.

## 7. Error logging coordination

markErrorLogged uses Symbol.for('nest-infra.error-logged') on extensible objects. The property is non-enumerable. isErrorLogged tests the marker, not actual delivery. The host chooses which layer emits a safe diagnostic log; nested layers can check the marker and avoid repeating stack traces. Primitive or frozen errors cannot be marked by the normal helper.

## 8. Extension and compatibility

Use the package-root exports, not internal file imports. Define consumer-specific exception subclasses and mapping functions; leave the response contract stable. The validation module exposes the registry, builder and field service; custom adapters should deliberately replace or extend only supported ValidatorType entries. Test module initialization and options precedence.

Cross-reference: [API index](API-Index), [DTO decorators](API-DTO-Decorators), [runtime validation](API-Runtime-Validation), [error documentation](API-Error-Documentation).
