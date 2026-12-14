# Exception implementation scenarios and acceptance tests

## Scenario A: stable typed errors

Create a code enum and mapping in a domain module; give each meaning a distinct string. Use the same error key when a client must perform the same recovery action. Do not expose SQL, credentials, stack traces or private IDs in data/details.

```ts
import { HttpStatus } from '@nestjs/common';
import { defineErrorCodes, NestInfraBaseException, assertUniqueErrorCodeDefinitions } from '@nest-infra/exception';
enum RecordCode { Missing = 'RECORD_1001', Conflict = 'RECORD_1002' }
const codes = defineErrorCodes({
  [RecordCode.Missing]: { message: 'Record not found', status: HttpStatus.NOT_FOUND },
  [RecordCode.Conflict]: { message: 'Record already exists', status: HttpStatus.CONFLICT },
});
assertUniqueErrorCodeDefinitions({ RecordCode });
function missing() {
  const definition = codes[RecordCode.Missing];
  return new NestInfraBaseException({
    message: definition.message, httpStatus: definition.status, devKey: RecordCode.Missing,
  });
}
```

Assert getStatus() is 404; getResponse() contains RECORD_1001 and a nonempty traceId. Invoke an actual Nest endpoint and confirm the HTTP body. When using GraphQL, assert the real errors[].extensions contract configured by your application, rather than assuming it matches REST.

## Scenario B: localized DTO with independent validation rules

```ts
import { validate } from 'class-validator';
import { IsStringFa, IsNotEmptyFa, MinLengthFa } from '@nest-infra/exception';
class CreateRecordDto {
  @IsNotEmptyFa({ fieldName: 'عنوان', devKey: 'VLD_RECORD_1001' })
  @IsStringFa({ fieldName: 'عنوان', devKey: 'VLD_RECORD_1002' })
  @MinLengthFa({ fieldName: 'عنوان', devKey: 'VLD_RECORD_1003', min: 3 })
  title!: string;
}
async function checkTitle() {
  const dto = Object.assign(new CreateRecordDto(), { title: '' });
  return validate(dto);
}
```

Call checkTitle() inside an async test. Check that the selected constraint context contains its devKey; do not assume decorator execution order or the first message is stable. For API use, register the ValidationPipe shown in the DTO guide. Use the actual signature of MinLengthFa from the reference; runtime rule options differ from decorator options. Test nested DTOs, arrays, unknown properties and absent properties. For optional input use host class-validator rules and verify omission explicitly.

## Scenario C: runtime rule configuration

The runtime builder is suitable for a trusted form schema that changes at configuration time. Select allowed ValidatorType values and validate option shapes in the host. A pattern is an executable regular expression: limit length and complexity, and do not blindly accept untrusted regex. Give each rule a distinct devKey context override. Cache constructed classes by trusted schema version; do not attach metadata to a shared class repeatedly.

Use the runtime module and example in [Runtime validation](Guide-Runtime-validation). Unknown adapter resolution must fail at configuration time. Test valid data, invalid data, missing rules, malformed options and schema-version changes. Explicitly avoid treating FieldValidatorService as an exhaustive validator.

## Scenario D: generated API error documentation

```json
{
  "codes": { "RECORD_1001": { "status": 404, "message": "Record not found" } },
  "rest": {
    "RecordsController.get": { "method": "GET", "path": ":id", "codes": ["RECORD_1001"] }
  },
  "graphql": {
    "record": { "type": "Query", "handler": "RecordsResolver.record", "codes": ["RECORD_1001"] }
  }
}
```

This is a hand-written illustrative catalog, not an analyzer output guarantee. Generate the real catalog using npx nest-error-docs from the consumer root. Verify a known route appears, modify a throw site, and check that --check fails until regeneration. In deployed builds explicitly copy the artifact to the intended path. Compare the documented REST response with the actual filter and compare GraphQL descriptions with introspection.

## Scenario E: correlation across packages

Initialize configureExceptionTraceIdResolver using Logger's currentRequestContext().correlationId or another host context. Send an inbound request with a safe correlation ID and exercise a failing DTO and business error. Assert the emitted traceId matches the response header. For non-HTTP work test explicit traceId or UUID fallback. If OpenTelemetry is used, distinguish the request correlation ID from the OTel trace ID.

## Acceptance matrix

| Test | Expected outcome |
|---|---|
| Explicit trace ID | Preserved. |
| Resolver returns undefined | UUID fallback. |
| Duplicate enum string | Uniqueness assertion throws. |
| Unsupported dynamic adapter | Registry resolve throws. |
| Unsupported direct field rule | Current API returns valid; host must reject unsupported config. |
| Multiple DTO rules fail | Each constraint retains the intended code, subject to caller options. |
| Missing catalog | Loader returns empty catalog; CI should reject missing required artifacts. |
| REST and GraphQL serialization | Matches host contract, not just error class. |
| Marked nested exception | Marker can be read; host avoids duplicate stack logging. |

The supported release passed package tests and independent Nest bootstrap smoke tests. These additional acceptance cases are a consumer test plan; they are not a claim that every sample or consumer filter has been executed.

[Home](Home) · [API index](API-Index)
