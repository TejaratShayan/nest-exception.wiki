# Troubleshooting and verification

| Symptom | Action |
|---|---|
| Generic Bad Request | Register a validation pipe with a consumer exception factory. |
| Missing trace ID correlation | Set the resolver once and confirm request context exists. |
| Duplicate devKey | Fix conflicting enum values or explicit throw sites, then regenerate docs. |
| Stale Swagger/GraphQL error catalog | Regenerate, review and run --check in CI. |
| Empty package files | Install version 0.1.2, not the initial staging placeholder. |

266 package tests passed for this release. Review your own DTO, REST filter and GraphQL exception behavior with real requests; consumer-specific analyzer parity is not guaranteed.

---
[Home](https://github.com/TejaratShayan/nest-exception/wiki/Home) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)
