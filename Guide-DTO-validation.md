# DTO validation

```ts
import { IsStringFa, IsNotEmptyFa, NestInfraValidationException }
  from '@nest-infra/exception';
import { ValidationPipe } from '@nestjs/common';

export class CreateDocumentDto {
  @IsNotEmptyFa({ fieldName: 'عنوان', devKey: 'VLD_DOC_1001' })
  @IsStringFa({ fieldName: 'عنوان', devKey: 'VLD_DOC_1002' })
  title!: string;
}

export const documentValidationPipe = new ValidationPipe({
  transform: true,
  whitelist: true,
  forbidNonWhitelisted: true,
  exceptionFactory(errors) {
    // Recursively find the first concrete error, including nested DTOs.
    const queue = [...errors];
    while (queue.length) {
      const error = queue.shift()!;
      const entries = Object.entries(error.constraints ?? {});
      if (entries.length) {
        const [constraint, message] = entries[0];
        return new NestInfraValidationException({
          message,
          devKey: error.contexts?.[constraint]?.devKey ?? 'VLD_COMMON_1001',
          propertyKey: error.property,
        });
      }
      queue.push(...(error.children ?? []));
    }
    return new NestInfraValidationException({
      message: 'Invalid input', devKey: 'VLD_COMMON_1001', propertyKey: 'input',
    });
  },
});
```

Register the pipe with app.useGlobalPipes(documentValidationPipe), or use it on a specific controller/resolver. This exception factory is consumer code: it deliberately emits the first validation failure; design an aggregate format if required. Register the fallback devKey in your catalog. Add class-transformer in the consumer if not already installed. GraphQL and REST can use different validation/formatting policies.

Decorators cover strings, numbers, arrays, booleans, enum/in/not-in, lengths, regex, dates, email, UUID, URL, slug, Iranian mobile and national identifiers. They use class-validator contexts for devKey. Check each exported decorator signature for option names (e.g. minimum numeric value versus minimum length). Format and checksum validation does not establish a person's identity.

---
[Home](https://github.com/TejaratShayan/nest-exception/wiki/Home) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)
