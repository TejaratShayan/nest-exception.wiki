# Trace correlation and duplicate logging

```ts
import { configureExceptionTraceIdResolver } from '@nest-infra/exception';
import { currentRequestContext } from '@nest-infra/logger';

configureExceptionTraceIdResolver(() => currentRequestContext()?.correlationId);
```

Run this once at startup if using Logger. Without Logger, provide the application's own request-context lookup. The package exports error-logged marker helpers for coordinating duplicate-error suppression; the application must choose which layer logs and which translates the exception. It does not automatically transmit errors to a sink.

---
[Home](https://github.com/TejaratShayan/nest-exception/wiki/Home) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)
