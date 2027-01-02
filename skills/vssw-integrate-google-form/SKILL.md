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
Never show the Google Form itself (no iframe, no new tab); if the app has one, replace it. Build the form with the app's design system: in React with react-hook-form and a Zod resolver; in a site with no framework with its own dialog (Bootstrap's modal, or `<dialog>`) and native validation.

**Register interest** is one email field and a "Notify me" button, with native email validation.

**Feedback** is a "Send Feedback…" item beside the About item (in the main menu if there is none) that opens a dialog, never a page of its own. The look to match is `strength.vamonossoftware.com` (Settings → Feedback), without its Bug/Suggestion/General choice and its own form, which predate the shared form:

- Title "Send feedback", then one line: "Found a bug or have an idea? Tell us."
- "Message": a 4-row text box, focused when the dialog opens. "Email (optional)": an email input. Each has a visible label.
- "Cancel" and "Send". "Send" is disabled while the message is blank, and while sending, when it reads "Sending…", so a second press cannot send twice.
- **Sent**: close the dialog, empty the form and show a short "Thanks, your feedback was sent." (a toast, announced to screen readers).
- **Not sent**: keep the dialog open with everything typed, and show the error beside the buttons. "Send" tries again. If the user closed the dialog meanwhile, reopen it.

## 3. Send only what the form needs
For in-app feedback, `docs/rules/rules/app.md` decides the fields: the message, the optional email, and the app's name, version and build, taken from the build and never from a constant in code. A site with no build sends what identifies its deployed files, such as the `?v=` on its script's address, and leaves out the build. Otherwise send the message and, if the user typed it, their email. Add context (`currentUrl`, `appVersion`) only if the user asked for it, and never an account id or other personal data without a privacy note next to the form saying it goes to Google.

## 4. Submit with a `no-cors` POST
In a browser; a native app sends the same form-encoded POST and can check the status.

```typescript
export async function submitToForm(formResponseUrl: string, fields: Record<string, string>) {
  const body = new FormData();
  for (const [entry, value] of Object.entries(fields)) body.append(entry, value);
  // no-cors lets the cross-origin POST through; the response is opaque, so not throwing is success.
  // The timeout makes a stalled connection fail, so that the user is told.
  await fetch(formResponseUrl, {
    method: 'POST',
    mode: 'no-cors',
    body,
    signal: AbortSignal.timeout(10_000),
  });
}
```

On a thrown error (offline, or the timeout), tell the user it could not be sent (for **feedback**: "Your feedback couldn't be sent"; for **register interest**: "We couldn't add you to the list") and keep what they typed.

## 5. Verify in the Sheet
An opaque response also "succeeds" when an `entry.<id>` is wrong — the answer is silently dropped. Before calling it done, send one test submission and confirm every field arrived in the linked Sheet; if you cannot open the Sheet, ask the user to look and say it is not confirmed. Also test, with a simulated failure, that the text is kept and can be sent again. Put the field ids in one constant, not scattered through the component.

## When not to use this
The input drives the product (orders, accounts), needs a reply inside the app, or must stay out of Google for legal reasons. Then it is product data: model it properly. For feedback, record that choice in an ADR.

## Smells
A new form for feedback when the shared one exists, an iframe of the Google Form, a feedback page where a dialog would do, a failed send that loses the text, a `feedback` table built for a contact form, `entry.123456` repeated across files, a user id sent with no privacy note, a form never checked in its Sheet.
