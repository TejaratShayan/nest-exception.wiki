# Runtime validation

For metadata-driven DTOs, import ValidationModule and inject RuntimeValidatorBuilder. Apply decorators during schema/class construction, not repeatedly on each request.

```ts
import { Injectable, Module } from '@nestjs/common';
import { validate } from 'class-validator';
import {
  ValidationModule, RuntimeValidatorBuilder, ValidatorType,
} from '@nest-infra/exception';

class DynamicDocument { title!: string; }

@Injectable()
class DynamicValidation {
  constructor(private readonly builder: RuntimeValidatorBuilder) {
    this.builder.apply(DynamicDocument.prototype, 'title', [
      { type: ValidatorType.IS_STRING, options: {} },
      { type: ValidatorType.MIN_LENGTH, options: { min: 3 },
        context: { devKey: 'VLD_DYNAMIC_1002' } },
    ], { fieldName: 'عنوان', devKey: 'VLD_DYNAMIC_1001' });
  }

  validateTitle(title: string) {
    return validate(Object.assign(new DynamicDocument(), { title }));
  }
}

@Module({ imports: [ValidationModule], providers: [DynamicValidation] })
export class DynamicValidationModule {}
```

ValidatorRegistry resolves registered adapters; RuntimeValidatorBuilder merges the field context with per-rule overrides. Common options: empty object for IS_STRING/IS_EMAIL/IS_UUID, min/max for lengths and array sizes, minValue/maxValue for numeric bounds, pattern (RegExp) for MATCHES, enumObj for IS_ENUM, values for IS_IN/IS_NOT_IN, isRequired for IS_DATE_CUSTOM. Use a distinct per-rule devKey where the error meanings differ.

FieldValidatorService.validate(value, validatorType, options?) returns { valid, defaultMessage }. **It implements only a subset and currently returns valid for unhandled types.** IS_NATIONAL_ID in this service follows the personal national-code check rather than the full decorator implementation. Do not rely on this service as an exhaustive authorization or validation boundary; prefer the registered adapters and class-validator.

---
[Home](https://github.com/TejaratShayan/nest-exception/wiki/Home) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)
