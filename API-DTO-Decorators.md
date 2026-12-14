# DTO Decorators | API reference

Localized class-validator decorator factories, their arguments and message helpers.

**Source version:** `@nest-infra/exception@0.1.2`. 38 exported names. Import from the package root. The signatures are extracted from its actual compiled declarations, not hand-written approximations. Private implementation members are omitted; protected extension points remain. The blocks are reference signatures, not standalone programs.

[API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## Symbols

- [ArrayMaxSizeFa](#arraymaxsizefa) (function)
- [ArrayMinSizeFa](#arrayminsizefa) (function)
- [ArrayNotEmptyFa](#arraynotemptyfa) (function)
- [faMessage](#famessage) (function)
- [FaMessageTranslate](#famessagetranslate) (constant)
- [IsArrayFa](#isarrayfa) (function)
- [IsBooleanFa](#isbooleanfa) (function)
- [IsBusinessNationalCodeFa](#isbusinessnationalcodefa) (function)
- [IsDateCustomFa](#isdatecustomfa) (function)
- [IsDateFa](#isdatefa) (function)
- [IsDateStringFa](#isdatestringfa) (function)
- [IsDefinedFa](#isdefinedfa) (function)
- [IsEmailFa](#isemailfa) (function)
- [IsEmptyFa](#isemptyfa) (function)
- [IsEnumFa](#isenumfa) (function)
- [IsInFa](#isinfa) (function)
- [IsIntFa](#isintfa) (function)
- [IsIranMobileFa](#isiranmobilefa) (function)
- [IsNationalCodeFa](#isnationalcodefa) (function)
- [IsNationalIdFa](#isnationalidfa) (function)
- [IsNegativeFa](#isnegativefa) (function)
- [IsNotEmptyFa](#isnotemptyfa) (function)
- [IsNotInFa](#isnotinfa) (function)
- [IsNumberFa](#isnumberfa) (function)
- [IsNumberStringFa](#isnumberstringfa) (function)
- [IsObjectFa](#isobjectfa) (function)
- [IsPhoneNumberFa](#isphonenumberfa) (function)
- [IsPositiveFa](#ispositivefa) (function)
- [IsSlug](#isslug) (function)
- [IsStringFa](#isstringfa) (function)
- [IsUrlFa](#isurlfa) (function)
- [IsUUIDFa](#isuuidfa) (function)
- [LengthFa](#lengthfa) (function)
- [MatchesFa](#matchesfa) (function)
- [MaxFa](#maxfa) (function)
- [MaxLengthFa](#maxlengthfa) (function)
- [MinFa](#minfa) (function)
- [MinLengthFa](#minlengthfa) (function)

## ArrayMaxSizeFa

Array length must not exceed the specified maximum.

```ts
export declare function ArrayMaxSizeFa(args: {
    fieldName: string;
    devKey: string;
    customMessage?: string;
    max: number;
    options?: ValidationOptions;
}): PropertyDecorator;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/decorators/class-validator/array-max-size.decorator.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## ArrayMinSizeFa

Array length must be at least the specified minimum.

```ts
export declare function ArrayMinSizeFa(args: {
    fieldName: string;
    devKey: string;
    customMessage?: string;
    min: number;
    options?: ValidationOptions;
}): PropertyDecorator;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/decorators/class-validator/array-min-size.decorator.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## ArrayNotEmptyFa

Requires a non-empty array.

```ts
export declare function ArrayNotEmptyFa(args: {
    fieldName: string;
    devKey: string;
    customMessage?: string;
    options?: ValidationOptions;
}): PropertyDecorator;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/decorators/class-validator/array-not-empty.decorator.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## faMessage

Formats localized validation message templates with supplied field arguments.

```ts
export declare function faMessage(template: string, fieldName: string, fistConstraint?: any, secondConstraint?: any): string;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/decorators/class-validator/fa-message.util.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## FaMessageTranslate

Localized validation message catalog.

```ts
export declare const FaMessageTranslate: {
    IsDefined: string;
    IsNotEmpty: string;
    IsEmpty: string;
    IsString: string;
    IsNumber: string;
    IsNumberString: string;
    IsInt: string;
    IsBoolean: string;
    Min: string;
    Max: string;
    IsPositive: string;
    IsNegative: string;
    MinLength: string;
    MaxLength: string;
    Length: string;
    ExactLength: string;
    IsEmail: string;
    IsPhoneNumber: string;
    IsUrl: string;
    IsUUID: string;
    IsDate: string;
    IsDateString: string;
    IsDateStringCustom: string;
    IsEnum: string;
    IsIn: string;
    IsNotIn: string;
    IsArray: string;
    ArrayNotEmpty: string;
    ArrayMinSize: string;
    ArrayMaxSize: string;
    IsObject: string;
    Matches: string;
    iranPhoneFormat: string;
    nationalCode: string;
    nationalId: string;
    businessNationalCode: string;
};
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/decorators/class-validator/fa-message.translate.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## IsArrayFa

Checks that the input is an array.

```ts
export declare function IsArrayFa(args: {
    fieldName: string;
    devKey: string;
    customMessage?: string;
    options?: ValidationOptions;
}): PropertyDecorator;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/decorators/class-validator/is-array.decorator.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## IsBooleanFa

Checks boolean type; do not assume strings are transformed automatically.

```ts
export declare function IsBooleanFa(args: {
    fieldName: string;
    devKey: string;
    customMessage?: string;
    options?: ValidationOptions;
}): PropertyDecorator;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/decorators/class-validator/is-boolean.decorator.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## IsBusinessNationalCodeFa

Checks the business national identifier format/checksum. It does not verify registration or identity.

```ts
export declare function IsBusinessNationalCodeFa(args: {
    fieldName: string;
    devKey: string;
    customMessage?: string;
    options?: ValidationOptions;
}): PropertyDecorator;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/decorators/class-validator/is-business-national-code.decorator.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## IsDateCustomFa

Custom date validation with isRequired behavior; see implementation for allowed date representation.

```ts
export declare function IsDateCustomFa(args: {
    fieldName: string;
    devKey: string;
    isRequired: boolean;
    customMessage?: string;
    options?: ValidationOptions;
}): PropertyDecorator;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/decorators/class-validator/is-date-custom-fa.decorator.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## IsDateFa

Checks a Date instance, not merely an ISO date string.

```ts
export declare function IsDateFa(args: {
    fieldName: string;
    devKey: string;
    customMessage?: string;
    options?: ValidationOptions;
}): PropertyDecorator;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/decorators/class-validator/is-date.decorator.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## IsDateStringFa

Checks a date string through class-validator.

```ts
export declare function IsDateStringFa(args: {
    fieldName: string;
    devKey: string;
    customMessage?: string;
    options?: ValidationOptions;
}): PropertyDecorator;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/decorators/class-validator/is-date-string.decorator.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## IsDefinedFa

Requires a defined non-null value.

```ts
export declare function IsDefinedFa(args: {
    fieldName: string;
    devKey: string;
    customMessage?: string;
    options?: ValidationOptions;
}): PropertyDecorator;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/decorators/class-validator/is-defined.decorator.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## IsEmailFa

Checks email format, not ownership or deliverability.

```ts
export declare function IsEmailFa(args: {
    fieldName: string;
    devKey: string;
    customMessage?: string;
    options?: ValidationOptions;
}): PropertyDecorator;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/decorators/class-validator/is-email.decorator.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## IsEmptyFa

Requires an empty value under class-validator semantics.

```ts
export declare function IsEmptyFa(args: {
    fieldName: string;
    devKey: string;
    customMessage?: string;
    options?: ValidationOptions;
}): PropertyDecorator;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/decorators/class-validator/is-empty.decorator.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## IsEnumFa

Checks membership in the supplied enum.

```ts
export declare function IsEnumFa(args: {
    fieldName: string;
    devKey: string;
    customMessage?: string;
    enumObj: object;
    options?: ValidationOptions;
}): PropertyDecorator;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/decorators/class-validator/is-enum.decorator.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## IsInFa

Checks membership in the supplied values.

```ts
export declare function IsInFa(args: {
    fieldName: string;
    devKey: string;
    customMessage?: string;
    values: any[];
    options?: ValidationOptions;
}): PropertyDecorator;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/decorators/class-validator/is-in.decorator.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## IsIntFa

Checks integer number type.

```ts
export declare function IsIntFa(args: {
    fieldName: string;
    devKey: string;
    customMessage?: string;
    options?: ValidationOptions;
}): PropertyDecorator;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/decorators/class-validator/is-int.decorator.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## IsIranMobileFa

Checks Iranian mobile-number format, not whether the number is assigned or owned.

```ts
export declare function IsIranMobileFa(args: {
    fieldName: string;
    devKey: string;
    customMessage?: string;
    options?: ValidationOptions;
}): PropertyDecorator;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/decorators/class-validator/is-iran-mobile.decorator.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## IsNationalCodeFa

Checks personal national identifier format/checksum; not identity verification.

```ts
export declare function IsNationalCodeFa(args: {
    fieldName: string;
    devKey: string;
    customMessage?: string;
    options?: ValidationOptions;
}): PropertyDecorator;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/decorators/class-validator/is-national-code.decorator.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## IsNationalIdFa

Accepts the implemented 10- or 11-character identifier checksum rules. Validate character requirements separately where necessary.

```ts
export declare function IsNationalIdFa(args: {
    fieldName: string;
    devKey: string;
    customMessage?: string;
    options?: ValidationOptions;
}): PropertyDecorator;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/decorators/class-validator/is-national-id.decorator.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## IsNegativeFa

Checks a negative number.

```ts
export declare function IsNegativeFa(args: {
    fieldName: string;
    devKey: string;
    customMessage?: string;
    options?: ValidationOptions;
}): PropertyDecorator;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/decorators/class-validator/is-negative.decorator.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## IsNotEmptyFa

Rejects empty values; pair with a type rule where needed.

```ts
export declare function IsNotEmptyFa(args: {
    fieldName: string;
    devKey: string;
    customMessage?: string;
    options?: ValidationOptions;
}): PropertyDecorator;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/decorators/class-validator/is-not-empty.decorator.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## IsNotInFa

Rejects members of the supplied values.

```ts
export declare function IsNotInFa(args: {
    fieldName: string;
    devKey: string;
    customMessage?: string;
    values: any[];
    options?: ValidationOptions;
}): PropertyDecorator;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/decorators/class-validator/is-not-in.decorator.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## IsNumberFa

Checks number type.

```ts
export declare function IsNumberFa(args: {
    fieldName: string;
    devKey: string;
    customMessage?: string;
    maxDecimalPlaces?: number;
    options?: ValidationOptions;
}): PropertyDecorator;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/decorators/class-validator/is-number.decorator.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## IsNumberStringFa

Checks numeric string format, not numeric type.

```ts
export declare function IsNumberStringFa(args: {
    fieldName: string;
    devKey: string;
    customMessage?: string;
    options?: ValidationOptions;
}): PropertyDecorator;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/decorators/class-validator/is-number-string.decorator.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## IsObjectFa

Checks an object value.

```ts
export declare function IsObjectFa(args: {
    fieldName: string;
    devKey: string;
    customMessage?: string;
    options?: ValidationOptions;
}): PropertyDecorator;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/decorators/class-validator/is-object.decorator.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## IsPhoneNumberFa

Checks phone format, not ownership.

```ts
export declare function IsPhoneNumberFa(args: {
    fieldName: string;
    devKey: string;
    customMessage?: string;
    options?: ValidationOptions;
}): PropertyDecorator;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/decorators/class-validator/is-phone-number.decorator.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## IsPositiveFa

Checks a positive number.

```ts
export declare function IsPositiveFa(args: {
    fieldName: string;
    devKey: string;
    customMessage?: string;
    options?: ValidationOptions;
}): PropertyDecorator;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/decorators/class-validator/is-positive.decorator.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## IsSlug

Checks slug syntax according to the package rule.

```ts
export declare function IsSlug(validationOptions?: ValidationOptions): (object: object, propertyName: string | symbol) => void;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/decorators/class-validator/is-slug.decorator.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## IsStringFa

Checks string type.

```ts
export declare function IsStringFa(args: {
    fieldName: string;
    devKey: string;
    customMessage?: string;
    options?: ValidationOptions;
}): PropertyDecorator;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/decorators/class-validator/is-string.decorator.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## IsUrlFa

Checks URL syntax, not whether an endpoint is trustworthy or reachable.

```ts
export declare function IsUrlFa(args: {
    fieldName: string;
    devKey: string;
    customMessage?: string;
    options?: ValidationOptions;
}): PropertyDecorator;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/decorators/class-validator/is-url.decorator.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## IsUUIDFa

Checks UUID format.

```ts
export declare function IsUUIDFa(args: {
    fieldName: string;
    devKey: string;
    customMessage?: string;
    options?: ValidationOptions;
    version?: Parameters<typeof IsUUID>[0];
}): PropertyDecorator;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/decorators/class-validator/is-uuid.decorator.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## LengthFa

Checks string length in the specified range.

```ts
export declare function LengthFa(args: {
    fieldName: string;
    devKey: string;
    customMessage?: string;
    min: number;
    max?: number;
    options?: ValidationOptions;
}): PropertyDecorator;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/decorators/class-validator/length.decorator.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## MatchesFa

Checks a value against the supplied regular expression.

```ts
export declare function MatchesFa(args: {
    fieldName: string;
    devKey: string;
    customMessage?: string;
    pattern: RegExp;
    options?: ValidationOptions;
}): PropertyDecorator;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/decorators/class-validator/matches.decorator.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## MaxFa

Checks an upper numeric bound.

```ts
export declare function MaxFa(args: {
    fieldName: string;
    devKey: string;
    customMessage?: string;
    maxValue: number;
    options?: ValidationOptions;
}): PropertyDecorator;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/decorators/class-validator/max.decorator.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## MaxLengthFa

Checks maximum string length.

```ts
export declare function MaxLengthFa(args: {
    fieldName: string;
    devKey: string;
    customMessage?: string;
    max: number;
    options?: ValidationOptions;
}): PropertyDecorator;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/decorators/class-validator/max-length.decorator.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## MinFa

Checks a lower numeric bound.

```ts
export declare function MinFa(args: {
    fieldName: string;
    devKey: string;
    customMessage?: string;
    minValue: number;
    options?: ValidationOptions;
}): PropertyDecorator;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/decorators/class-validator/min.decorator.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## MinLengthFa

Checks minimum string length.

```ts
export declare function MinLengthFa(args: {
    fieldName: string;
    devKey: string;
    customMessage?: string;
    min: number;
    options?: ValidationOptions;
}): PropertyDecorator;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/decorators/class-validator/min-length.decorator.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)
