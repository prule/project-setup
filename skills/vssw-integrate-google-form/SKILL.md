---
name: vssw-integrate-google-form
description: >
  Collects simple user input — feedback, a support message, a survey, a
  waitlist, register-interest or newsletter email — through a Google Form
  behind the app's own native form, instead of a custom table or API. Use whenever
  asked to add feedback, a support form, a survey, a waitlist or email capture.
---

# Integrate Google Form Skill

Build vs buy (`docs/Integrations.md`): collecting a message or an email is not the product, so do not build tables, routes or models for it. A Google Form behind the app's own UI is enough.

## 1. Say what you are doing
Tell the user you are using a Google Form.

- **In-app feedback** goes to the one form that every app shares. Its `formResponse` URL and `entry.<id>` values are in the user's project standards (a `CLAUDE.md` above the repo); ask if you cannot find them. Never create a second form.
- **Anything else** (a survey, a waitlist, register interest) needs its own form. The user creates it, links a Sheet, and gives you its `formResponse` URL and the `entry.<id>` of each field (from the form's pre-filled link).

## 2. Native UI
Never show the Google Form itself (no iframe, no new tab). Build the form with the app's design system, in React with react-hook-form and a Zod resolver: for **feedback**, a "Send Feedback…" item beside the About item, opening a dialog with a message box and optional email; one email field and a "Notify me" button for **register interest**, with native email validation.

## 3. Send only what the form needs
For in-app feedback, `docs/rules/rules/app.md` decides the fields: the message, the optional email, and the app's name, version and build, taken from the build and never from a constant in code. Otherwise send the message and, if the user typed it, their email. Add context (`currentUrl`, `appVersion`) only if the user asked for it, and never an account id or other personal data without a privacy note next to the form saying it goes to Google.

## 4. Submit with a `no-cors` POST
In a browser; a native app sends the same form-encoded POST and can check the status.

```typescript
export async function submitToForm(formResponseUrl: string, fields: Record<string, string>) {
  const body = new FormData();
  for (const [entry, value] of Object.entries(fields)) body.append(entry, value);
  // no-cors lets the cross-origin POST through; the response is opaque, so not throwing is success.
  await fetch(formResponseUrl, { method: 'POST', mode: 'no-cors', body });
}
```

On a thrown network error, tell the user it could not be sent (for **feedback**: "Your feedback couldn't be sent"; for **register interest**: "We couldn't add you to the list") and keep what they typed.

## 5. Verify in the Sheet
An opaque response also "succeeds" when an `entry.<id>` is wrong — the answer is silently dropped. Before calling it done, send one test submission and confirm every field arrived in the linked Sheet. Put the field ids in one constant, not scattered through the component.

## When not to use this
The input drives the product (orders, accounts), needs a reply inside the app, or must stay out of Google for legal reasons. Then it is product data: model it properly. For feedback, record that choice in an ADR.

## Smells
A new form for feedback when the shared one exists, an iframe of the Google Form, a `feedback` table built for a contact form, `entry.123456` repeated across files, a user id sent with no privacy note, a form never checked in its Sheet.
