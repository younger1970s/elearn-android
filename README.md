# eLearning Android

| File | Role |
|---|---|
| `elearn_auto_android.user.js` | Android build of the auto-completion userscript (registration + course + test) |

## What you need on the phone

| Item | Required? | Notes |
|---|---|---|
| A userscript-capable browser | **Yes** | **Firefox for Android** is the reliable choice - it supports userscript manager extensions from <https://addons.mozilla.org>. Most Chromium-based Android browsers (Chrome, Brave, Edge) do not support extensions; Kiwi Browser is discontinued |
| A userscript manager | **Yes** | **Tampermonkey** or **Violentmonkey** (both available for Firefox for Android - recommend Violentmoney) |
| `elearn_auto_android.user.js` | **Yes** | This folder |

Nothing else is needed - the script has no server dependency.

## Widget Install

Install the widget, and follow the instructions in the popup.  Ensure Firefox is installed.  Should take you to the violentmonkey extension page to add to Firefox.

## Getting the script onto the phone

Transfer `elearn_auto_android.user.js` to the phone any way you like (email
it to yourself, Google Drive, USB, or `adb push`), or host it and open it in
Firefox directly.

## Installing in Firefox for Android

1. Open Firefox, go to <https://addons.mozilla.org> and install
   **Tampermonkey** (or Violentmonkey).
2. Open the userscript file (from the downloaded file or a URL). Tampermonkey
   usually shows an **Install** screen automatically - tap **Install**.
   Alternatively: Tampermonkey icon -> **Dashboard** -> **Utilities** ->
   **Import from file** and pick `elearn_auto_android.user.js`.
3. In the script list, tap the script -> **Edit** and adjust `CONFIG` if you
   want (see below) -> **Save**.

## What to edit in `elearn_auto_android.user.js`

`CONFIG` at the top of the file:

```js
const CONFIG = {
  username: "...",
  email: "...",
  confirm_email: "...",
  password: "",            // <-- FILL ON THE PHONE ONLY, never commit
  confirm_password: "",
  first_name: "...",
  last_name: "...",
  dealership_search: "...",
  dealership_exact: "...",
  dealership_select: "exact",
  brand: "N/A - No affiliation",
};
```

- The script also shows an **in-page credentials dialog** on the registration
  page (username / email / password / confirm password), so on Android you can
  simply type the details there instead of editing the file - the password is
  never stored in the repo either way.
- Keep `password` / `confirm_password` empty in any shared copy of the file.

## Android-specific behavior in this build

- **Touch-first events:** Android browsers drive the course with
  `touchstart`/`touchend`; the script dispatches the matching touch event
  sequence (instead of mouse events) when it runs on a touch device.
- **Responsive UI:** the status chip and dialogs are capped to the viewport
  width so they fit a phone screen.
- **Rotation:** switching between portrait and landscape mid-course is fine;
  the script tracks slides by id, not layout.

## Running it

1. Open the registration page:
   `https://siriusxmelearning.com/pages/Registration.aspx?op=1&UserId=-1&Action=ADD`
2. Enter details in the credentials dialog if asked, continue.
3. Tap the reCAPTCHA "I am not a robot" checkbox yourself - the one step that
   stays human (Google blocks automation and it is against their terms). The
   script taps Register as soon as the CAPTCHA token appears.
4. Hands-off from there: course launch and every quiz answer are automated.
   The status chip in the corner shows progress.

## Troubleshooting

| Symptom | Fix |
|---|---|
| Script does not run at all | Is Tampermonkey enabled for the site on Firefox Android? Check the extension's per-site settings |
| Nothing happens on a page | Reload; check the chip and Firefox's remote debugging console |
| Repeats a click / waits | Guards use a 90 s window - run `__elearnAuto.reset()` in the page console and reload |
| Choice clicked but not selected | Mobile fallback relies on touch events; if it still fails, send the `[elearn-auto]` console lines from the phone |

## Safety notes

- The script contains quiz answers and your registration details once
  configured - treat a filled-in copy as sensitive.
- Never commit a copy with a password, and never commit `logs/`.
