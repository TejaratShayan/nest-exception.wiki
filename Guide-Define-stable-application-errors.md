# Define stable application errors

```ts
// document.errors.ts
import { HttpStatus } from '@nestjs/common';
import {
  ErrorCodeMap, assertUniqueErrorCodeDefinitions, NestInfraBaseException,
} from '@nest-infra/exception';

export enum DocumentErrorCode {
  DOC_1001 = 'DOC_1001',
  DOC_1002 = 'DOC_1002',
}

export const documentErrors: ErrorCodeMap<DocumentErrorCode> = {
  [DocumentErrorCode.DOC_1001]: {
    status: HttpStatus.NOT_FOUND, message: 'Document not found',
  },
  [DocumentErrorCode.DOC_1002]: {
    status: HttpStatus.CONFLICT, message: 'Document already exists',
  },
};

export function documentException(key: DocumentErrorCode) {
  const definition = documentErrors[key];
  return new NestInfraBaseException({
    devKey: key,
    httpStatus: definition.status,
    message: definition.message,
  });
}

assertUniqueErrorCodeDefinitions({ DocumentErrorCode });
```

Use the helper in your own application service (not in a controller-only error handler):

```ts
// documents.service.ts -- application fragment
const document = await repository.findById(id);
if (!document) throw documentException(DocumentErrorCode.DOC_1001);
return document;
```

Assign a unique string to each error meaning. Keep mappings typed and complete; do not reuse an error code for unrelated failures. Existing clients can depend on devKey without parsing message text. Call assertUniqueErrorCodeDefinitions once with every application's enum group at startup; the assertion above is a small example, not global discovery.

### Response contract

NestInfraBaseException extends Nest HttpException. The default HTTP exception filter serializes its object response (a custom filter can change it).

```json
{
  "statusCode": 404,
  "httpStatus": "NOT_FOUND",
  "message": "Document not found",
  "devKey": "DOC_1001",
  "traceId": "example-request-id"
}
```

Options: message, httpStatus, devKey are required; data is exposed as details; propertyKey and traceId are optional. Never place passwords, tokens, raw stack traces, SQL or personal information in details. An explicit traceId wins over the configured resolver, then a random UUID is generated. The package does not install a global filter or a universal success response envelope. GraphQL transport errors need application-specific formatting.

---
[Home](https://github.com/TejaratShayan/nest-exception/wiki/Home) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)
