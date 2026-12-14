# Error Documentation | API reference

Operation catalogs, AST analyzer, loaders, Markdown, Swagger and GraphQL schema enrichment.

**Source version:** `@nest-infra/exception@0.1.2`. 33 exported names. Import from the package root. The signatures are extracted from its actual compiled declarations, not hand-written approximations. Private implementation members are omitted; protected extension points remain. The blocks are reference signatures, not standalone programs.

[API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## Symbols

- [addOperationErrorDocsToSdl](#addoperationerrordocstosdl) (function)
- [analyzeOperationErrors](#analyzeoperationerrors) (function)
- [applyOperationErrorDocsToSchema](#applyoperationerrordocstoschema) (function)
- [applyOperationErrorDocsToSwagger](#applyoperationerrordocstoswagger) (function)
- [configureErrorDocsServiceName](#configureerrordocsservicename) (function)
- [createGatewayProgram](#creategatewayprogram) (function)
- [describeGraphqlOperationErrors](#describegraphqloperationerrors) (function)
- [emptyOperationErrorDocs](#emptyoperationerrordocs) (function)
- [ErrorCodeCatalog](#errorcodecatalog) (interface)
- [ErrorCodeCatalogItem](#errorcodecatalogitem) (interface)
- [errorExample](#errorexample) (function)
- [GATEWAY_ERROR_RESPONSE_SCHEMA](#gateway_error_response_schema) (constant)
- [gatewayErrorResponseSchema](#gatewayerrorresponseschema) (function)
- [generateErrorCodeCatalog](#generateerrorcodecatalog) (function)
- [generateErrorCodeJson](#generateerrorcodejson) (function)
- [generateErrorCodeMarkdown](#generateerrorcodemarkdown) (function)
- [GRAPHQL_ERRORS_HEADING](#graphql_errors_heading) (constant)
- [GraphqlOperationErrors](#graphqloperationerrors) (interface)
- [loadErrorCodeCatalog](#loaderrorcodecatalog) (function)
- [loadOperationErrorDocs](#loadoperationerrordocs) (function)
- [markdownCell](#markdowncell) (function)
- [OPERATION_ERROR_DOCS_FILE](#operation_error_docs_file) (constant)
- [OperationErrorCode](#operationerrorcode) (interface)
- [OperationErrorDocs](#operationerrordocs) (interface)
- [operationErrorDocsCandidates](#operationerrordocscandidates) (function)
- [OperationErrorRow](#operationerrorrow) (interface)
- [operationErrorRows](#operationerrorrows) (function)
- [operationErrorTable](#operationerrortable) (function)
- [resolveErrorCodeJsonPath](#resolveerrorcodejsonpath) (function)
- [restErrorResponses](#resterrorresponses) (function)
- [RestOperationErrors](#restoperationerrors) (interface)
- [restRouteForOperation](#restrouteforoperation) (function)
- [writeErrorCodeMarkdown](#writeerrorcodemarkdown) (function)

## addOperationErrorDocsToSdl

Export from graphql-error-docs. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare function addOperationErrorDocsToSdl(sdl: string, docs: OperationErrorDocs): string;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/error-docs/graphql-error-docs.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## analyzeOperationErrors

Builds the operation error catalog by traversing TypeScript AST relationships. Uses project conventions; cannot guarantee all dynamically resolved throws.

```ts
export declare function analyzeOperationErrors(projectRoot?: string): OperationErrorDocs;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/error-docs/analyzer/operation-errors.analyzer.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## applyOperationErrorDocsToSchema

Adds operation error descriptions to an existing GraphQL schema, including the federation service SDL path. Does not install error formatting.

```ts
export declare function applyOperationErrorDocsToSchema(schema: GraphQLSchema, docs: OperationErrorDocs): GraphQLSchema;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/error-docs/graphql-error-docs.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## applyOperationErrorDocsToSwagger

Mutates the existing OpenAPI document for known routes. Uses a legacy wrapped error envelope; adapt if your actual HTTP filter differs.

```ts
export declare function applyOperationErrorDocsToSwagger(document: OpenAPIObject, docs: OperationErrorDocs): OpenAPIObject;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/error-docs/swagger-error-docs.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## configureErrorDocsServiceName

Export from swagger-error-docs. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare function configureErrorDocsServiceName(name: string): void;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/error-docs/swagger-error-docs.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## createGatewayProgram

Creates the TypeScript program used by the legacy-named operation analyzer. It is an analysis helper, not a Nest gateway bootstrap.

```ts
export declare function createGatewayProgram(projectRoot?: string): ts.Program;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/error-docs/analyzer/operation-errors.analyzer.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## describeGraphqlOperationErrors

Export from graphql-error-docs. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare function describeGraphqlOperationErrors(description: string | undefined | null, operation: string, docs: OperationErrorDocs): string | undefined;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/error-docs/graphql-error-docs.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## emptyOperationErrorDocs

Export from operation-error-docs.loader. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare function emptyOperationErrorDocs(): OperationErrorDocs;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/error-docs/operation-error-docs.loader.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## ErrorCodeCatalog

TypeScript contract used by error-code-doc-generator.util. Import as a type when no runtime value is needed.

```ts
export interface ErrorCodeCatalog {
    items: ErrorCodeCatalogItem[];
}
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/error-docs/error-code-doc-generator.util.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## ErrorCodeCatalogItem

TypeScript contract used by error-code-doc-generator.util. Import as a type when no runtime value is needed.

```ts
export interface ErrorCodeCatalogItem {
    code: string;
    status: string;
    message: string;
    decorator: string;
    field: string;
    property: string;
    serviceName: string;
}
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/error-docs/error-code-doc-generator.util.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## errorExample

Export from swagger-error-docs. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare function errorExample(row: OperationErrorRow, url: string): Record<string, unknown>;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/error-docs/swagger-error-docs.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## GATEWAY_ERROR_RESPONSE_SCHEMA

Exported constant or dependency-injection token. See the declared type and linked implementation for its exact value and usage.

```ts
export declare const GATEWAY_ERROR_RESPONSE_SCHEMA = "GatewayErrorResponse";
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/error-docs/swagger-error-docs.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## gatewayErrorResponseSchema

Export from swagger-error-docs. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare function gatewayErrorResponseSchema(): SchemaObject;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/error-docs/swagger-error-docs.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## generateErrorCodeCatalog

Export from error-code-doc-generator.util. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare function generateErrorCodeCatalog(): ErrorCodeCatalogItem[];
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/error-docs/error-code-doc-generator.util.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## generateErrorCodeJson

Export from error-code-doc-generator.util. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare function generateErrorCodeJson(items?: ErrorCodeCatalogItem[]): string;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/error-docs/error-code-doc-generator.util.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## generateErrorCodeMarkdown

Export from error-code-doc-generator.util. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare function generateErrorCodeMarkdown(items?: ErrorCodeCatalogItem[]): string;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/error-docs/error-code-doc-generator.util.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## GRAPHQL_ERRORS_HEADING

Exported constant or dependency-injection token. See the declared type and linked implementation for its exact value and usage.

```ts
export declare const GRAPHQL_ERRORS_HEADING = "**\u062E\u0637\u0627\u0647\u0627\u06CC \u0645\u0645\u06A9\u0646**";
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/error-docs/graphql-error-docs.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## GraphqlOperationErrors

TypeScript contract used by operation-error-docs.types. Import as a type when no runtime value is needed.

```ts
export interface GraphqlOperationErrors {
    type: 'Query' | 'Mutation';
    handler: string;
    codes: string[];
}
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/error-docs/operation-error-docs.types.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## loadErrorCodeCatalog

Export from error-code-doc-generator.util. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare function loadErrorCodeCatalog(): ErrorCodeCatalogItem[];
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/error-docs/error-code-doc-generator.util.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## loadOperationErrorDocs

Loads the first readable catalog candidate. Missing/unreadable data produces an empty catalog; make missing catalogs an acceptance failure if required.

```ts
export declare function loadOperationErrorDocs(candidates?: string[]): OperationErrorDocs;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/error-docs/operation-error-docs.loader.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## markdownCell

Export from operation-error-docs.format. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare function markdownCell(text: string): string;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/error-docs/operation-error-docs.format.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## OPERATION_ERROR_DOCS_FILE

Exported constant or dependency-injection token. See the declared type and linked implementation for its exact value and usage.

```ts
export declare const OPERATION_ERROR_DOCS_FILE = "error-code-operations.json";
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/error-docs/operation-error-docs.loader.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## OperationErrorCode

TypeScript contract used by operation-error-docs.types. Import as a type when no runtime value is needed.

```ts
export interface OperationErrorCode {
    status: number | null;
    message: string;
}
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/error-docs/operation-error-docs.types.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## OperationErrorDocs

TypeScript contract used by operation-error-docs.types. Import as a type when no runtime value is needed.

```ts
export interface OperationErrorDocs {
    codes: Record<string, OperationErrorCode>;
    rest: Record<string, RestOperationErrors>;
    graphql: Record<string, GraphqlOperationErrors>;
}
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/error-docs/operation-error-docs.types.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## operationErrorDocsCandidates

Export from operation-error-docs.loader. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare function operationErrorDocsCandidates(baseDir?: string): string[];
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/error-docs/operation-error-docs.loader.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## OperationErrorRow

TypeScript contract used by operation-error-docs.format. Import as a type when no runtime value is needed.

```ts
export interface OperationErrorRow {
    code: string;
    status: number | null;
    message: string;
}
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/error-docs/operation-error-docs.format.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## operationErrorRows

Export from operation-error-docs.format. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare function operationErrorRows(codes: readonly string[], docs: OperationErrorDocs): OperationErrorRow[];
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/error-docs/operation-error-docs.format.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## operationErrorTable

Export from operation-error-docs.format. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare function operationErrorTable(rows: readonly OperationErrorRow[], withStatus: boolean): string;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/error-docs/operation-error-docs.format.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## resolveErrorCodeJsonPath

Export from error-code-doc-generator.util. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare function resolveErrorCodeJsonPath(): string | null;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/error-docs/error-code-doc-generator.util.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## restErrorResponses

Export from swagger-error-docs. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare function restErrorResponses(route: RestOperationErrors, docs: OperationErrorDocs, url: string): Record<string, ResponseObject>;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/error-docs/swagger-error-docs.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## RestOperationErrors

TypeScript contract used by operation-error-docs.types. Import as a type when no runtime value is needed.

```ts
export interface RestOperationErrors {
    method: string;
    path: string;
    codes: string[];
}
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/error-docs/operation-error-docs.types.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## restRouteForOperation

Export from swagger-error-docs. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare function restRouteForOperation(operationId: string, docs: OperationErrorDocs): RestOperationErrors | undefined;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/error-docs/swagger-error-docs.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## writeErrorCodeMarkdown

Export from error-code-doc-generator.util. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare function writeErrorCodeMarkdown(): string;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/error-docs/error-code-doc-generator.util.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)
