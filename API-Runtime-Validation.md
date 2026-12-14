# Runtime Validation | API reference

Nest validation module, dynamic adapter registry, runtime decorator builder, field checks and options.

**Source version:** `@nest-infra/exception@0.1.2`. 47 exported names. Import from the package root. The signatures are extracted from its actual compiled declarations, not hand-written approximations. Private implementation members are omitted; protected extension points remain. The blocks are reference signatures, not standalone programs.

[API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## Symbols

- [ArrayMaxSizeOptions](#arraymaxsizeoptions) (interface)
- [ArrayMinSizeOptions](#arrayminsizeoptions) (interface)
- [ArrayNotEmptyOptions](#arraynotemptyoptions) (type)
- [EmptyOptions](#emptyoptions) (type)
- [FieldValidationResult](#fieldvalidationresult) (interface)
- [FieldValidatorService](#fieldvalidatorservice) (class)
- [IsArrayOptions](#isarrayoptions) (type)
- [IsBooleanOptions](#isbooleanoptions) (type)
- [IsBusinessNationalCodeOptions](#isbusinessnationalcodeoptions) (type)
- [IsDateCustomOptions](#isdatecustomoptions) (interface)
- [IsDateOptions](#isdateoptions) (type)
- [IsDateStringOptions](#isdatestringoptions) (type)
- [IsDefinedOptions](#isdefinedoptions) (type)
- [IsEmailOptions](#isemailoptions) (type)
- [IsEmptyOptions](#isemptyoptions) (type)
- [IsEnumOptions](#isenumoptions) (interface)
- [IsInOptions](#isinoptions) (interface)
- [IsIntOptions](#isintoptions) (type)
- [IsIranMobileOptions](#isiranmobileoptions) (type)
- [IsNationalCodeOptions](#isnationalcodeoptions) (type)
- [IsNationalIdOptions](#isnationalidoptions) (type)
- [IsNegativeOptions](#isnegativeoptions) (type)
- [IsNotEmptyOptions](#isnotemptyoptions) (type)
- [IsNotInOptions](#isnotinoptions) (interface)
- [IsNumberOptions](#isnumberoptions) (type)
- [IsNumberStringOptions](#isnumberstringoptions) (type)
- [IsObjectOptions](#isobjectoptions) (type)
- [IsPhoneNumberOptions](#isphonenumberoptions) (type)
- [IsPositiveOptions](#ispositiveoptions) (type)
- [IsSlugOptions](#isslugoptions) (type)
- [IsStringOptions](#isstringoptions) (type)
- [IsUrlOptions](#isurloptions) (type)
- [IsUUIDOptions](#isuuidoptions) (type)
- [IValidatorAdapter](#ivalidatoradapter) (interface)
- [LengthOptions](#lengthoptions) (interface)
- [MatchesOptions](#matchesoptions) (interface)
- [MaxLengthOptions](#maxlengthoptions) (interface)
- [MaxOptions](#maxoptions) (interface)
- [MinLengthOptions](#minlengthoptions) (interface)
- [MinOptions](#minoptions) (interface)
- [RuntimeValidatorBuilder](#runtimevalidatorbuilder) (class)
- [ValidationContext](#validationcontext) (interface)
- [ValidationModule](#validationmodule) (class)
- [ValidatorDefinition](#validatordefinition) (interface)
- [ValidatorOptionsMap](#validatoroptionsmap) (type)
- [ValidatorRegistry](#validatorregistry) (class)
- [ValidatorType](#validatortype) (enum)

## ArrayMaxSizeOptions

Configuration contract for ArrayMaxSize. Optional fields are marked with ?; the runtime guide covers defaults and validation.

```ts
export interface ArrayMaxSizeOptions {
    max: number;
}
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/validation/contracts/validator-options.interface.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## ArrayMinSizeOptions

Configuration contract for ArrayMinSize. Optional fields are marked with ?; the runtime guide covers defaults and validation.

```ts
export interface ArrayMinSizeOptions {
    min: number;
}
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/validation/contracts/validator-options.interface.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## ArrayNotEmptyOptions

Configuration contract for ArrayNotEmpty. Optional fields are marked with ?; the runtime guide covers defaults and validation.

```ts
export type ArrayNotEmptyOptions = EmptyOptions;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/validation/contracts/validator-options.interface.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## EmptyOptions

Configuration contract for Empty. Optional fields are marked with ?; the runtime guide covers defaults and validation.

```ts
export type EmptyOptions = Record<string, never>;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/validation/contracts/validator-options.interface.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## FieldValidationResult

Result contract returned by the corresponding operation.

```ts
export interface FieldValidationResult {
    valid: boolean;
    defaultMessage: string;
}
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/validation/services/field-validator.service.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## FieldValidatorService

Direct value checking for a subset of ValidatorType. Unimplemented types currently return valid; not a complete security boundary. Prefer DTO decorators for complete rules.

```ts
export declare class FieldValidatorService {
    validate(value: unknown, validatorType: ValidatorType, options?: Record<string, unknown>): FieldValidationResult;
}
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/validation/services/field-validator.service.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## IsArrayOptions

Configuration contract for IsArray. Optional fields are marked with ?; the runtime guide covers defaults and validation.

```ts
export type IsArrayOptions = EmptyOptions;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/validation/contracts/validator-options.interface.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## IsBooleanOptions

Configuration contract for IsBoolean. Optional fields are marked with ?; the runtime guide covers defaults and validation.

```ts
export type IsBooleanOptions = EmptyOptions;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/validation/contracts/validator-options.interface.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## IsBusinessNationalCodeOptions

Configuration contract for IsBusinessNationalCode. Optional fields are marked with ?; the runtime guide covers defaults and validation.

```ts
export type IsBusinessNationalCodeOptions = EmptyOptions;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/validation/contracts/validator-options.interface.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## IsDateCustomOptions

Configuration contract for IsDateCustom. Optional fields are marked with ?; the runtime guide covers defaults and validation.

```ts
export interface IsDateCustomOptions {
    isRequired: boolean;
}
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/validation/contracts/validator-options.interface.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## IsDateOptions

Configuration contract for IsDate. Optional fields are marked with ?; the runtime guide covers defaults and validation.

```ts
export type IsDateOptions = EmptyOptions;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/validation/contracts/validator-options.interface.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## IsDateStringOptions

Configuration contract for IsDateString. Optional fields are marked with ?; the runtime guide covers defaults and validation.

```ts
export type IsDateStringOptions = EmptyOptions;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/validation/contracts/validator-options.interface.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## IsDefinedOptions

Configuration contract for IsDefined. Optional fields are marked with ?; the runtime guide covers defaults and validation.

```ts
export type IsDefinedOptions = EmptyOptions;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/validation/contracts/validator-options.interface.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## IsEmailOptions

Configuration contract for IsEmail. Optional fields are marked with ?; the runtime guide covers defaults and validation.

```ts
export type IsEmailOptions = EmptyOptions;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/validation/contracts/validator-options.interface.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## IsEmptyOptions

Configuration contract for IsEmpty. Optional fields are marked with ?; the runtime guide covers defaults and validation.

```ts
export type IsEmptyOptions = EmptyOptions;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/validation/contracts/validator-options.interface.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## IsEnumOptions

Configuration contract for IsEnum. Optional fields are marked with ?; the runtime guide covers defaults and validation.

```ts
export interface IsEnumOptions {
    enumObj: object;
}
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/validation/contracts/validator-options.interface.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## IsInOptions

Configuration contract for IsIn. Optional fields are marked with ?; the runtime guide covers defaults and validation.

```ts
export interface IsInOptions {
    values: unknown[];
}
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/validation/contracts/validator-options.interface.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## IsIntOptions

Configuration contract for IsInt. Optional fields are marked with ?; the runtime guide covers defaults and validation.

```ts
export type IsIntOptions = EmptyOptions;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/validation/contracts/validator-options.interface.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## IsIranMobileOptions

Configuration contract for IsIranMobile. Optional fields are marked with ?; the runtime guide covers defaults and validation.

```ts
export type IsIranMobileOptions = EmptyOptions;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/validation/contracts/validator-options.interface.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## IsNationalCodeOptions

Configuration contract for IsNationalCode. Optional fields are marked with ?; the runtime guide covers defaults and validation.

```ts
export type IsNationalCodeOptions = EmptyOptions;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/validation/contracts/validator-options.interface.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## IsNationalIdOptions

Configuration contract for IsNationalId. Optional fields are marked with ?; the runtime guide covers defaults and validation.

```ts
export type IsNationalIdOptions = EmptyOptions;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/validation/contracts/validator-options.interface.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## IsNegativeOptions

Configuration contract for IsNegative. Optional fields are marked with ?; the runtime guide covers defaults and validation.

```ts
export type IsNegativeOptions = EmptyOptions;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/validation/contracts/validator-options.interface.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## IsNotEmptyOptions

Configuration contract for IsNotEmpty. Optional fields are marked with ?; the runtime guide covers defaults and validation.

```ts
export type IsNotEmptyOptions = EmptyOptions;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/validation/contracts/validator-options.interface.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## IsNotInOptions

Configuration contract for IsNotIn. Optional fields are marked with ?; the runtime guide covers defaults and validation.

```ts
export interface IsNotInOptions {
    values: unknown[];
}
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/validation/contracts/validator-options.interface.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## IsNumberOptions

Configuration contract for IsNumber. Optional fields are marked with ?; the runtime guide covers defaults and validation.

```ts
export type IsNumberOptions = EmptyOptions;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/validation/contracts/validator-options.interface.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## IsNumberStringOptions

Configuration contract for IsNumberString. Optional fields are marked with ?; the runtime guide covers defaults and validation.

```ts
export type IsNumberStringOptions = EmptyOptions;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/validation/contracts/validator-options.interface.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## IsObjectOptions

Configuration contract for IsObject. Optional fields are marked with ?; the runtime guide covers defaults and validation.

```ts
export type IsObjectOptions = EmptyOptions;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/validation/contracts/validator-options.interface.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## IsPhoneNumberOptions

Configuration contract for IsPhoneNumber. Optional fields are marked with ?; the runtime guide covers defaults and validation.

```ts
export type IsPhoneNumberOptions = EmptyOptions;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/validation/contracts/validator-options.interface.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## IsPositiveOptions

Configuration contract for IsPositive. Optional fields are marked with ?; the runtime guide covers defaults and validation.

```ts
export type IsPositiveOptions = EmptyOptions;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/validation/contracts/validator-options.interface.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## IsSlugOptions

Configuration contract for IsSlug. Optional fields are marked with ?; the runtime guide covers defaults and validation.

```ts
export type IsSlugOptions = EmptyOptions;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/validation/contracts/validator-options.interface.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## IsStringOptions

Configuration contract for IsString. Optional fields are marked with ?; the runtime guide covers defaults and validation.

```ts
export type IsStringOptions = EmptyOptions;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/validation/contracts/validator-options.interface.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## IsUrlOptions

Configuration contract for IsUrl. Optional fields are marked with ?; the runtime guide covers defaults and validation.

```ts
export type IsUrlOptions = EmptyOptions;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/validation/contracts/validator-options.interface.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## IsUUIDOptions

Configuration contract for IsUUID. Optional fields are marked with ?; the runtime guide covers defaults and validation.

```ts
export type IsUUIDOptions = EmptyOptions;
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/validation/contracts/validator-options.interface.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## IValidatorAdapter

TypeScript contract used by validator-adapter.interface. Import as a type when no runtime value is needed.

```ts
export interface IValidatorAdapter<TOptions = unknown> {
    readonly type: ValidatorType;
    create(options: TOptions, context: ValidationContext): PropertyDecorator;
}
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/validation/contracts/validator-adapter.interface.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## LengthOptions

Configuration contract for Length. Optional fields are marked with ?; the runtime guide covers defaults and validation.

```ts
export interface LengthOptions {
    min: number;
    max?: number;
}
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/validation/contracts/validator-options.interface.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## MatchesOptions

Configuration contract for Matches. Optional fields are marked with ?; the runtime guide covers defaults and validation.

```ts
export interface MatchesOptions {
    pattern: RegExp;
}
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/validation/contracts/validator-options.interface.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## MaxLengthOptions

Configuration contract for MaxLength. Optional fields are marked with ?; the runtime guide covers defaults and validation.

```ts
export interface MaxLengthOptions {
    max: number;
}
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/validation/contracts/validator-options.interface.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## MaxOptions

Configuration contract for Max. Optional fields are marked with ?; the runtime guide covers defaults and validation.

```ts
export interface MaxOptions {
    maxValue: number;
}
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/validation/contracts/validator-options.interface.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## MinLengthOptions

Configuration contract for MinLength. Optional fields are marked with ?; the runtime guide covers defaults and validation.

```ts
export interface MinLengthOptions {
    min: number;
}
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/validation/contracts/validator-options.interface.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## MinOptions

Configuration contract for Min. Optional fields are marked with ?; the runtime guide covers defaults and validation.

```ts
export interface MinOptions {
    minValue: number;
}
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/validation/contracts/validator-options.interface.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## RuntimeValidatorBuilder

Resolves the adapter for each definition, merges contexts and applies class-validator decorators to a target property. Apply once during class construction.

```ts
export declare class RuntimeValidatorBuilder {
    constructor(registry: ValidatorRegistry);
    apply(target: object, propertyKey: string | symbol, validators: ValidatorDefinition[], context: ValidationContext): void;
}
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/validation/builder/runtime-validator.builder.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## ValidationContext

TypeScript contract used by validator-context.interface. Import as a type when no runtime value is needed.

```ts
export interface ValidationContext {
    fieldName: string;
    devKey: string;
    customMessage?: string;
    validationOptions?: ValidationOptions;
}
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/validation/contracts/validator-context.interface.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## ValidationModule

Registers the built-in adapters and exports the validation services for dependency injection.

```ts
export declare class ValidationModule {
    constructor(registry: ValidatorRegistry, arrayMaxSize: ArrayMaxSizeAdapter, arrayMinSize: ArrayMinSizeAdapter, arrayNotEmpty: ArrayNotEmptyAdapter, isArray: IsArrayAdapter, isBoolean: IsBooleanAdapter, isBusinessNationalCode: IsBusinessNationalCodeAdapter, isDate: IsDateAdapter, isDateCustom: IsDateCustomAdapter, isDateString: IsDateStringAdapter, isDefined: IsDefinedAdapter, isEmail: IsEmailAdapter, isEmpty: IsEmptyAdapter, isEnum: IsEnumAdapter, isIn: IsInAdapter, isInt: IsIntAdapter, isIranMobile: IsIranMobileAdapter, isNationalCode: IsNationalCodeAdapter, isNationalId: IsNationalIdAdapter, isNegative: IsNegativeAdapter, isNotEmpty: IsNotEmptyAdapter, isNotIn: IsNotInAdapter, isNumber: IsNumberAdapter, isNumberString: IsNumberStringAdapter, isObject: IsObjectAdapter, isPhoneNumber: IsPhoneNumberAdapter, isPositive: IsPositiveAdapter, isSlug: IsSlugAdapter, isString: IsStringAdapter, isUrl: IsUrlAdapter, isUUID: IsUUIDAdapter, length: LengthAdapter, matches: MatchesAdapter, max: MaxAdapter, maxLength: MaxLengthAdapter, min: MinAdapter, minLength: MinLengthAdapter);
}
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/validation/validation.module.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## ValidatorDefinition

TypeScript contract used by validator-definition.interface. Import as a type when no runtime value is needed.

```ts
export interface ValidatorDefinition<T extends ValidatorType = ValidatorType> {
    type: T;
    options: ValidatorOptionsMap[T];
    context?: Partial<ValidationContext>;
}
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/validation/contracts/validator-definition.interface.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## ValidatorOptionsMap

TypeScript contract used by validator-options.interface. Import as a type when no runtime value is needed.

```ts
export type ValidatorOptionsMap = {
    [ValidatorType.IS_NOT_EMPTY]: IsNotEmptyOptions;
    [ValidatorType.IS_STRING]: IsStringOptions;
    [ValidatorType.IS_ARRAY]: IsArrayOptions;
    [ValidatorType.IS_DEFINED]: IsDefinedOptions;
    [ValidatorType.IS_OBJECT]: IsObjectOptions;
    [ValidatorType.IS_BOOLEAN]: IsBooleanOptions;
    [ValidatorType.IS_EMPTY]: IsEmptyOptions;
    [ValidatorType.IS_DATE]: IsDateOptions;
    [ValidatorType.IS_INT]: IsIntOptions;
    [ValidatorType.IS_POSITIVE]: IsPositiveOptions;
    [ValidatorType.IS_NEGATIVE]: IsNegativeOptions;
    [ValidatorType.IS_NUMBER]: IsNumberOptions;
    [ValidatorType.IS_EMAIL]: IsEmailOptions;
    [ValidatorType.IS_URL]: IsUrlOptions;
    [ValidatorType.IS_UUID]: IsUUIDOptions;
    [ValidatorType.IS_PHONE_NUMBER]: IsPhoneNumberOptions;
    [ValidatorType.IS_DATE_STRING]: IsDateStringOptions;
    [ValidatorType.IS_NUMBER_STRING]: IsNumberStringOptions;
    [ValidatorType.MAX_LENGTH]: MaxLengthOptions;
    [ValidatorType.MIN_LENGTH]: MinLengthOptions;
    [ValidatorType.ARRAY_MAX_SIZE]: ArrayMaxSizeOptions;
    [ValidatorType.ARRAY_MIN_SIZE]: ArrayMinSizeOptions;
    [ValidatorType.ARRAY_NOT_EMPTY]: ArrayNotEmptyOptions;
    [ValidatorType.MIN]: MinOptions;
    [ValidatorType.MAX]: MaxOptions;
    [ValidatorType.LENGTH]: LengthOptions;
    [ValidatorType.MATCHES]: MatchesOptions;
    [ValidatorType.IS_ENUM]: IsEnumOptions;
    [ValidatorType.IS_IN]: IsInOptions;
    [ValidatorType.IS_NOT_IN]: IsNotInOptions;
    [ValidatorType.IS_DATE_CUSTOM]: IsDateCustomOptions;
    [ValidatorType.IS_NATIONAL_CODE]: IsNationalCodeOptions;
    [ValidatorType.IS_BUSINESS_NATIONAL_CODE]: IsBusinessNationalCodeOptions;
    [ValidatorType.IS_NATIONAL_ID]: IsNationalIdOptions;
    [ValidatorType.IS_IRAN_MOBILE]: IsIranMobileOptions;
    [ValidatorType.IS_SLUG]: IsSlugOptions;
};
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/validation/contracts/validator-options.interface.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## ValidatorRegistry

Maps ValidatorType to adapters. Registration replaces an entry for the same type; resolve throws when no adapter exists.

```ts
export declare class ValidatorRegistry {
    register(adapter: IValidatorAdapter<unknown>): void;
    resolve<T extends ValidatorType>(type: T): IValidatorAdapter<ValidatorOptionsMap[T]>;
}
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/validation/registry/validator.registry.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)

## ValidatorType

Named values used by the package contract. Use the declared members rather than inventing strings.

```ts
export declare enum ValidatorType {
    IS_NOT_EMPTY = "IS_NOT_EMPTY",
    IS_STRING = "IS_STRING",
    IS_ARRAY = "IS_ARRAY",
    IS_DEFINED = "IS_DEFINED",
    IS_OBJECT = "IS_OBJECT",
    IS_BOOLEAN = "IS_BOOLEAN",
    IS_EMPTY = "IS_EMPTY",
    IS_DATE = "IS_DATE",
    IS_INT = "IS_INT",
    IS_POSITIVE = "IS_POSITIVE",
    IS_NEGATIVE = "IS_NEGATIVE",
    IS_NUMBER = "IS_NUMBER",
    IS_EMAIL = "IS_EMAIL",
    IS_URL = "IS_URL",
    IS_UUID = "IS_UUID",
    IS_PHONE_NUMBER = "IS_PHONE_NUMBER",
    IS_DATE_STRING = "IS_DATE_STRING",
    IS_NUMBER_STRING = "IS_NUMBER_STRING",
    MAX_LENGTH = "MAX_LENGTH",
    MIN_LENGTH = "MIN_LENGTH",
    ARRAY_MAX_SIZE = "ARRAY_MAX_SIZE",
    ARRAY_MIN_SIZE = "ARRAY_MIN_SIZE",
    ARRAY_NOT_EMPTY = "ARRAY_NOT_EMPTY",
    MIN = "MIN",
    MAX = "MAX",
    LENGTH = "LENGTH",
    MATCHES = "MATCHES",
    IS_ENUM = "IS_ENUM",
    IS_IN = "IS_IN",
    IS_NOT_IN = "IS_NOT_IN",
    IS_DATE_CUSTOM = "IS_DATE_CUSTOM",
    IS_NATIONAL_CODE = "IS_NATIONAL_CODE",
    IS_BUSINESS_NATIONAL_CODE = "IS_BUSINESS_NATIONAL_CODE",
    IS_NATIONAL_ID = "IS_NATIONAL_ID",
    IS_IRAN_MOBILE = "IS_IRAN_MOBILE",
    IS_SLUG = "IS_SLUG"
}
```

[Implementation](https://github.com/TejaratShayan/nest-exception/blob/v0.1.2/src/validation/registry/validator.types.ts) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)
