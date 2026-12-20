# BolType

![License: MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)
![Platform: Windows](https://img.shields.io/badge/Platform-Windows-blue?style=flat-square)
![Hinglish](https://img.shields.io/badge/Hinglish-Roman-orange?style=flat-square)
![Free](https://img.shields.io/badge/Free-own%20Groq%20key-brightgreen?style=flat-square)

![BolType speaking pill illustration](docs/boltype-pill.png)

Free voice dictation for Windows. Hold your shortcut, speak, release — clean
text lands right at your cursor, in any app. No word limit, no subscription.

BolType is made for Hinglish speakers: speak Hindi + English mixed, and it
writes Roman Hinglish the way you spoke it. Correct yourself mid-sentence
("teen baje, nahi chaar baje") and only the corrected version stays.

## Quick start

1. Download the Windows installer from Releases and install it.
2. Get a free Groq API key from https://console.groq.com/keys
   (name it anything, choose "No expiration").
3. Open BolType → Settings → paste your Groq key. Never share your key
   with anyone; it stays on your own computer.
4. Choose your dictation shortcut in Settings (for example Ctrl+Win,
   hold-to-talk). Every user can pick their own shortcut.
5. Click into any text box, hold the shortcut, speak, release.
   A small black pill shows while you speak and disappears when you stop.

## Why free?

BolType uses **your own free Groq key** (bring your own key). Groq's free
tier is generous for personal dictation, so there is no BolType word cap
and no plan to buy. Local/offline models are also available in Settings.

## Privacy

- Your API key is stored only on your computer.
- Audio goes only to the provider you choose (Groq by default) for
  transcription and cleanup.
- BolType does not read your screen.

## Credit and license

BolType is based on [OpenWhispr](https://github.com/OpenWhispr/openwhispr),
an open-source dictation app by the OpenWhispr Team, used under the MIT
License. The original copyright notice is kept in `LICENSE`, and credits
are in `NOTICE`. Changes in BolType: name/branding, a small Wispr-style
speaking pill with the big preview panel off by default, Groq + Roman
Hinglish cleanup defaults, and starter dictionary words.

BolType is not affiliated with Wispr or Wispr Flow.
