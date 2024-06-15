## On this page

- [On this page](#on-this-page)
- [Validators](#validators)
- [How to use the builtin validators](#how-to-use-the-builtin-validators)
- [The `alwaysValid` validator](#the-alwaysvalid-validator)
- [Validating `boolean` values](#validating-boolean-values)
- [Validating related fields](#validating-related-fields)
- [Custom validation rules](#custom-validation-rules)
  - [Special note on required validator](#special-note-on-required-validator)

## Validators

Validators are functions that takes a value to validate and returns `undefined` if there is no error and an
error message (`string`) if there is an error.

You can use the builtin validators from `simple-form` or your own or a combination.

## How to use the builtin validators

The builtin validators are available with the `useValidationRules` hook like.

```ts
const { required, maxLength } = useValidationRules();
```

The builtin validators are functions that returns a `Validator<T>` which in itself is a function, so when you
use a validator in a form definition, you must invoke it.

```ts
const fd = useFormDefinition<FormFields>({
  fields: {
    name: {
      validators: [required(), maxLength(50)]
    },
    age: {
      validators: [required()]
    }
  }
});
```

Some validators takes some configuration parameters, but they all take an optional `errorMessage` as the last parameter. If 
you call them without the `errorMessage` parameter, they use the error messages from `simple-form`, but you have the
opportunity to override it  with a custom message.

```diff ts
const fd = useFormDefinition<FormFields>({
  fields: {
    name: {
-      validators: [required(), maxLength(50)]
+      validators: [required("Please tell us your name."), maxLength(50, "Oops no more than 50 characters.)]
    },
    age: {
-      validators: [required()]
+      validators: [required("Enter your age.")]
    }
  }
});
```

## The `alwaysValid` validator

`simple-form` exposes an `alwaysValid` validator which always returns `undefined` meaning no error.

This can come in handy when constructing an array of validators dynamically.

Assume our component has a prop telling if `age` is a required field.

```ts
type Props = {
  ageRequired: boolean;
};

const PersonForm = (props: Props) => {
  const { ageRequired } = props;
  //... the rest of the component
}
```

The `age` field is defined like this so far:

```ts
  age: {
    validators: [required(), min(3)]
  },
```

We only want to include the `required` validator if `ageRequired` is `true`.

```diff ts
  age: {
-   validators: [required(), min(3)]
+   validators: ageRequired ? [required(), min(3), max(125)] : [min(3), max(125)]
  },
```

This works, but as you can see we repeat the `min(3)` validator because we want this regardless of
`ageRequired`. If we had more validators we could easily forget one in the two situations. Instead
we can use `alwaysValid` which makes it easier to create the array.

```diff ts
  age: {
-   validators: [required(), min(3)]
+   validators: [ageRequired ? required() : alwaysValid, min(3), max(125)]
  },
```

Now we only specify the other validators one time.

> Note `alwaysValid` is not a function like the rest of the validators. This is because the other 
> validators are functions so they can take a custom error message, but as `alwaysValid` never 
> returns an error, it can be just a constant.

## Validating `boolean` values

A common use case is to have a checkbox for something like _Please accept our terms_. You want the
user to check this checkbox before submitting the form.

This can be accomplished with the `equal` validator.

```ts
const fd = useFormDefinition<FormFields>({
  fields: {
    name: {
      validators: [required(), maxLength(50)]
    },
    age: {
      validators: [min(3), max(125)]
    },
    acceptTerms: {
      validators: [required("Please accept the terms."), equal(true, "Please accept the terms")]
    }
  }
});
```

```tsx
<Box display="flex" flexDirection="column" alignItems="flex-start" gap={1}>
  <FormTextField formManager={fm} fieldName="name" label="Name" />
  <FormNumberField formManager={fm} fieldName="age" label="Age" />
  <FormCheckbox formManager={fm} fieldName="acceptTerms" label="Please accept our terms" />
  <Button onClick={handleSubmit}>SUBMIT</Button>
</Box>
```

We must also use the `required` validator because all validators should allow a `null` value.

![Equal validator](assets/validators-01-equal.png)

## Validating related fields

It is easy to create validation rules that ensures some relation between two or more fields. Let create an
example where the user should enter a persons working hours.

```ts
type FormFields = {
  fromHours: number;
  toHours: number;
};
```

```ts
const fromHoursDefaultValidators = [required(), min(5), max(23)];
const toHoursDefaultValidators = [required(), min(5), max(23)];

const fd = useFormDefinition<FormFields>({
  fields: {
    fromHours: {
      validators: fromHoursDefaultValidators
    },
    toHours: {
      validators: toHoursDefaultValidators
    }
  }
});
```

```tsx
<Box display="flex" flexDirection="column" alignItems="flex-start" gap={1}>
  <FormNumberField formManager={fm} fieldName="fromHours" label="From hours" />
  <FormNumberField formManager={fm} fieldName="toHours" label="To hours" />
  <Button onClick={handleSubmit}>SUBMIT</Button>
</Box>
```

![Related fields](assets/validators-02-related.png)

Both values should be between 5 and 23 and we also want `fromHours` to be less than `toHours`.

```ts
fm.onChange.fromHours = value => {
  fm.setValidators("toHours", [...fromHoursDefaultValidators, hasValue(value) ? min(value + 1) : alwaysValid]);
};

fm.onChange.toHours = value => {
  fm.setValidators("fromHours", [...toHoursDefaultValidators, hasValue(value) ? max(value - 1) : alwaysValid]);
};
```

If the user enters _8_ in `fromHours` and then _7_ in `toHours` the validators reports these errors.

![Related fields validators](assets/validators-03-related.png)

If you think this is too intrusive you can omit one of the `onChange` handlers. This will only report the 
error on the field you choose in the `fm.setValidators` call.

![Related fields validators](assets/validators-04-related.png)

> The reason it actually works when you are only changing the validators for one of the fields, is
> because when validators are changed for one field, all the fields in the form is revalidated.

This example also show some other useful concepts. We have some default validation rules for each field and
we don't want to duplicate them in the `useFormDefinition` call and in the `fm.onChange` event handler.
To avoid this, we create a local value `fromHoursDefaultValidators` and use it both places.

Also note that we set the `min` validator twice for `toHours` field. The first time `min(5)` ensures that 
the user can never enter a value below _5_ and the second ensures that the value is less than the value of
the `toHours` field. We validation is performed, it occurs in the order the validators appears in the array
and when an error is found, validation for that field is terminated.

if the user enters `7` in `toHours` the validators for `fromHours` would be:
```ts
[required(), min(5), max(23), min(7-1)]
```

You could also supply a custom error message to the last validator.

```
[required(), min(5), max(23), min(7-1, "From hours must be less than To Hours")]
```

![Related fields validators](assets/validators-05-related.png)

```ts
fm.onChange.fromHours = value => {
  fm.setValidators("toHours", [...fromHoursDefaultValidators, hasValue(value) ? min(value + 1, "To hours must be greater than From hours.") : alwaysValid]);
};

fm.onChange.toHours = value => {
  fm.setValidators("fromHours", [...toHoursDefaultValidators, hasValue(value) ? max(value - 1, "From hours must be less than To hours.") : alwaysValid]);
};
```

## Custom validation rules

If the validators from `simple-form` aren't sufficient, you can easily create your own.

Your validator must be a `Validator<T>` where `T` is the type it is validating - this ensures you can't by mistake
apply it to a field of another type than `T`.

The validator should return `undefined` if there are no errors and an error message otherwise. The validator should not
return any errors if the value is `null` (because this should be handled by the `required` validator).

Say you only want to allow odd numbers for a field.

```ts
const odd: Validator<number> = value => (hasValue(value) && value % 2 !== 0 ? "Must be an odd number" : undefined);
```

You can then use it like this:

```ts
mustBeOdd: {
  validators: [odd]
}
```

If you are exporting the validator and intent to use it other places, you should create it like the builtin validators, 
taking a parameter for an optional custom error message.

```ts
const odd =
  (errorMessage?: string): Validator<number> =>
  value =>
    hasValue(value) && value % 2 !== 0 ? errorMessage ?? "Must be an odd number" : undefined;
```

And then invoke it when you use it:

```ts
mustBeOdd: {
  validators: [odd()]
}
```

### Special note on required validator

Have you noticed that you don't have to tell the form components when the value is required other than using the
`required` validator? How does `simple-form` find out that among the array of validators (which are functions)
one of them is the `required` validator? It does so by looking at the name of the function. This is the reason the
`required` validator is implemented using `function` syntax and not arrow syntax.

```ts
const required = <T>(errorMessage?: string): Validator<T> =>
  // Must be written like this because the name of the function returned must start with "required".
  function required(value) {
    return hasValue(value) ? undefined : errorMessage ?? "Value is required";
  };
```

You can create your own validators for required (for instance I use a special version for usage with Facebook's draft editor).
The only requirement is that you implement it as above and that your function starts with "required" in the name.