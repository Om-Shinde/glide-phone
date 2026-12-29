# Glide for Android

Say what you want, and Glide does it on your phone, using your own ChatGPT sign-in. No computer and no API key needed.

## [⬇ Download Glide.apk](https://github.com/Om-Shinde/glide-phone/releases/latest/download/Glide.apk)

Android 11 or newer · 64 KB · test version

## Set up

1. Open this page on your phone and tap **Download** above. Open the file and allow the install.
2. Open Glide and tap **Continue with ChatGPT**. Sign in in your browser and allow plan usage.
3. Type a task and tap **Go**. The first time, turn on **Glide phone control** in Accessibility.
   If that switch is grey: Settings → Apps → Glide → ⋮ → **Allow restricted settings**, then try again.

If Play Protect blocks the install, don't turn it off. Install from a computer over USB instead: `adb install -r Glide.apk`

## What it will not do

- Pay, buy or order. It stops and leaves that button to you.
- Type passwords, PINs, codes or card numbers, or send a screen that asks for them.
- Read or open the banking, UPI, wallet, password and login-code apps it recognises.
- Answer Android's own permission pop-ups. It waits for you to choose.
- Send, delete, call, install or share without asking you first.

These checks look at app names and the words on screen, so they can miss something. Keep an eye on it, and tap **Stop** at any time.

## What it shares

While a task runs, the text on screen, and sometimes a picture of it, goes to OpenAI under your own account. Glide has no server, ads or tracking.
It asks Android for internet access and network state only, plus the Accessibility switch you turn on yourself.

Glide is an independent project, not made by OpenAI. Some ideas come from studying [OpenPhoneUse](https://github.com/joungminsung/OpenPhoneUse) (MIT).
