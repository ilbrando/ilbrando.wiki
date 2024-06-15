## On this page
- [On this page](#on-this-page)
- [Changing Form Definition](#changing-form-definition)
- [Change the validators dynamically](#change-the-validators-dynamically)
- [Disabling fields](#disabling-fields)
- [The `alwaysValid` validator](#the-alwaysvalid-validator)

## Changing Form Definition

Often the form definition is static like this:

```ts
type FormFields = {
  name: string;
  age: number;
};

const fd = useFormDefinition<FormFields>({
  fields: {
    name: {
      validators: [required(), maxLength(20)]
    },
    age: {
      validators: [required(), min(3)]
    }
  }
});
```

But sometimes we need to change the form definition based on the field values.
Lets assume we also have some fields regarding the persons employment.

```ts
type FormFields = {
  name: string;
  age: number;
  isEmployed: boolean;
  companyName: string;
  jobTitle: string;
};
```

When the person has employment (`isEmployed === true`), the fields `companyName` and `jobTitle` are 
required otherwise they are not. We can't just add the `required` validator because that would make
them required when the person is not employed.

## Change the validators dynamically

We want to change the validation rules when `isEmployed` changes. We can do this with ´fm.onChange`
which has an event handler for each field.

```ts
fm.onChange.isEmployed = value => {
  const isRequired = value ?? false; // Null is considered the same as false.
  fm.setValidators("companyName", isRequired ? [required()] : []);
  fm.setValidators("jobTitle", isRequired ? [required()] : []);
};
```

When `isEmployed` is not checked:

![isEmployed is not checked](assets/change-form-definition-01-validator.png)


When `isEmployed` is checked:

![isEmployed is checked](assets/change-form-definition-02-validator.png)

## Disabling fields

In the example above the user can fill out the `companyName` and `jobTitle` fields even when
`isEmployed` is not checked. We want to prevent this by disabling the fields.

```diff ts
fm.onChange.isEmployed = value => {
  const isRequired = value ?? false; // Null is considered the same as false.
  fm.setValidators("companyName", isRequired ? [required()] : []);
  fm.setValidators("jobTitle", isRequired ? [required()] : []);
+ fm.setIsDisabled("companyName", !isRequired);
+ fm.setIsDisabled("jobTitle", !isRequired);
};
```

With this change `companyName` and `jobTitle` are disabled whenever `isEmployed` is changed to 
`true`. But we also need to set the initial state because otherwise they will be enabled until
`isEmployed` is changed.

```diff ts
  const fd = useFormDefinition<FormFields>({
    fields: {
      name: {
        validators: [required()]
      },
      age: {
        validators: [required(), min(3)]
      },
      isEmployed: {
+       initialValue: false
      },
      companyName: {
+       initialIsDisabled: true
      },
      jobTitle: {
+       initialIsDisabled: true
      }
    }
  });
```

We also set the initial value of `isEmployed` to false. This isn't really necessary because we consider
`null` to mean `false`, but it makes all the relationship between the initial values a bit more clear.

> You must be aware that when you set an event handler `fm.onChange.isEmployed, you are setting a
> property, not adding a handler. If you set it again somewhere else in your code the first value will
> be lost. I recommend only setting these in one place in the code and typically right after the
> `getFormManager` call.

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

Now we must only include the `required` validator if `ageRequired` is `true`.

```diff ts
    age: {
-     validators: [required(), min(3)]
+     validators: ageRequired ? [required(), min(3)] : [required(), min(3)]
    },
```

This works, but as you can see we repeat the `min(3)` validator because we want this regardless of
`ageRequired`. If we had more validators we could easily forget one in the two situations. Instead
we can use `alwaysValid` which makes it easier to create the array.

```diff ts
    age: {
-     validators: [required(), min(3)]
+     validators: [ageRequired ? required() : alwaysValid, min(3)]
    },
```

Now we only specify the other validators one time.

> Note `alwaysValid` is not a function like the rest of the validators. This is because the other 
> validators are functions so they can take a custom error message, but as `alwaysValid` never 
> returns an error, it can be just a constant.