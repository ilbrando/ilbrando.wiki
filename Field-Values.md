**On this page**
- [Field values](#field-values)
- [Modified field values](#modified-field-values)

## Field values

You get field values from the form manager with `fm.values.FIELD_NAME`. Of course you always have access
to the entire form state (it's returned from the `useFormDefinition` hook), but you should use the
form manager instead, because it handles a few issues:

- If the validation of the field results in an error, the value is `null`.
- If the field is disabled, the value is `null`.

> On [Create Form Components](Create-Form-Components) you can se some examples on how to use disabled fields.

## Modified field values

The form manager also has an object of modified field values `fm.modifiedValues`. If no fields have been modified
this is an empty object. If your backend supports partial updates, you can use this object to submit to the backend.

If you only want to know if there are any modified values, you can use `fm.hasModifiedValues`.

A common use case for this is disabling the submit button. When creating a new entity, you should not disable
the submit button, because clicking it should reveal all errors (this happens when you call `fm.validateForm`). If
you disable the button, the user has no way of knowing why it is disabled.

When editing an existing entity however it is ok to disable the submit button until the user makes some changes.
This indicates to the user, that there aren't anything to save and the only way an error can occur is if the
user enters an invalid value and then this is shown right away because the field is touched.

You should also take `isSubmitting` state into account.

**Creating an entity**
```tsx
<Button onClick={handleSubmit} disabled={isSubmitting}>SUBMIT</Button>
```

**Editing an entity**
```tsx
<Button onClick={handleSubmit} disabled={isSubmitting || !fm.hasModifiedValues}>SUBMIT</Button>
```
