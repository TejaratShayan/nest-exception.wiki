# Error catalog, Swagger and GraphQL

Generate the operation-level catalog from the consuming project:

```bash
npx nest-check-devkeys src
npx nest-error-docs
npx nest-error-docs --check
```

The first command is a line-based duplicate devKey usage guard; it excludes test files and cannot resolve aliases, literals, dynamic expressions or multiline properties. Combine it with runtime enum uniqueness checks. Do not treat this scanner as a general static analyzer.

The operation analyzer produces src/error-code-operations.json with codes, rest and graphql maps. Run from the consumer root; it follows the source discovery conventions in [operation-errors.analyzer.ts](https://github.com/TejaratShayan/nest-exception/blob/main/src/error-docs/analyzer/operation-errors.analyzer.ts). Validate generated output against actual routes and throw sites before using it as a contract. The --check mode detects drift and exits nonzero without rewriting the file.

Use the exports in [error-docs](https://github.com/TejaratShayan/nest-exception/tree/main/src/error-docs/) to load the catalog, format operation error tables, build Swagger response examples and attach GraphQL error documentation in the consumer. Supply explicit file paths when loading a catalog from a packaged app. The package does not auto-refresh a running schema, register Swagger, or guarantee every dynamic throw is discovered.

```ts
import { resolve } from 'node:path';
import {
  loadOperationErrorDocs, applyOperationErrorDocsToSchema,
  applyOperationErrorDocsToSwagger, configureErrorDocsServiceName,
} from '@nest-infra/exception';

const docs = loadOperationErrorDocs([
  resolve(process.cwd(), 'src/error-code-operations.json'),
  resolve(process.cwd(), 'dist/error-code-operations.json'),
]);
configureErrorDocsServiceName('documents-api');
// In your existing GraphQL options:
// transformSchema: schema => applyOperationErrorDocsToSchema(schema, docs)
// After SwaggerModule.createDocument:
// applyOperationErrorDocsToSwagger(document, docs)
```

**Important:** Swagger helpers in this version document a legacy wrapped error envelope (GatewayErrorResponse), not the raw NestInfraBaseException response shown above. Only use them as-is if your consumer filter implements that envelope; otherwise adapt the generated responses. GraphQL formatting depends on the host driver and exception policy. A missing catalog is handled as an empty catalog; make missing/stale documentation a CI failure.

---
[Home](https://github.com/TejaratShayan/nest-exception/wiki/Home) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)
