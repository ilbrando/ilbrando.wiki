**On this page**
- [Localization](#localization)
  - [Formatting validation rule values](#formatting-validation-rule-values)


## Localization

The error messages produced by the validation rules can all be localized.

You can use the `LocalizationProvider` to set the current locale. You should wrap your entire application
inside this.

```tsx
<LocalizationProvider value={{ locale: "daDK" }}>
  // Your application goes here.
</LocalizationProvider>
```

The supported locales are hard coded into the product (feel free to submit a PR if you need a locale that is missing).

You can also override the texts of individual messages if you want them to be different in your application.

```tsx
<LocalizationProvider value={{ locale: "enUS", overrides: () => ({ required: "Come on, we really want a value here." }) }}>
  // Your application goes here
</LocalizationProvider>
```

If you write your own validators, you can access the texts using the `useLocalization` hook.

```tsx
const { texts } = useLocalization();
// ...
editor.setFieldValue(editor.value, texts.invalidValue);
```

### Formatting validation rule values

Some validators take a parameter as input - like `min(3)` - and show this input in the error message. In order to
format these values properly the localization system uses a `format` function. You can use your own by providing
it in the value to `LocalizationProvider`.

```tsx
<LocalizationProvider
  value={{
    locale: "daDK",
    format: value => {
      if (value instanceof Date) return value.toISOString();
      return value.toString();
    },
  }}
>
```

When you override some texts using `overrides` you supply a function which is called with the `format` function. If the rule 
you override takes an argument which is included in the error message, you should format it with this function.