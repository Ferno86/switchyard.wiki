# createAccount Demo

**Video:** https://youtu.be/0DBAh2S-4KI

## What the video shows
1. **Empty submit** – clicking *Create account* with nothing typed shows required-field errors for login name, password, and email.
2. **Partial information** – For this I completed the login name and password but left the email address blank, which left an error saying I need to fill this portion in.
3. **Complete and valid** – all fields filled in correctly; a green success message appears and the form resets. (Accounts are not stored; this demonstrates the flow.)

## How the validation works
`CreateAccountView.jsx` keeps the form values and an `errors` object in state. On submit it calls `validateAccount(form)` from `src/utils/validation.js`; if the returned object is empty the account is "created", otherwise each error is shown beside its field by the `FormField` component. Typing in a field clears that field's error.
