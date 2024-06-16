**On this page**
- [Localization](#localization)


## Localization

The error messages produced by the validation rules can all be localized.

You can use the `LocalizationProvider` to set the current locale. You should wrap your entire application
inside this.

```tsx
<LocalizationProvider value={{ locale: "daDK" }}>
  // Your application goes here
</LocalizationProvider>
```

The supported locales are hard coded into the product (feel free to submit a PR if you need a locale that is missing).

You can also override the texts of individual messages if you want them to be different in your application.

```tsx
<LocalizationProvider value={{ locale: "enUS", overrides: { required: "Come on, we really want a value here." } }}>
  // Your application goes here
</LocalizationProvider>
```

If you write your own validators, you can access the texts using the `useLocalization` hook.

```tsx
const { texts } = useLocalization();
// ...
editor.setFieldValue(editor.value, texts.invalidValue);
```
