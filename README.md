# Yap: private voice dictation for Mac, Windows, iPhone and Android

Hold a shortcut, speak, and let go. Yap turns your speech into clean, punctuated text and types it into the app you are using: email, documents, chat, browsers, terminals and coding agents. Speech recognition runs on your own device, so your recordings are not uploaded.

**[Download Yap](https://yapapp.cc/download?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026)** · [Website](https://yapapp.cc/?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026) · [Pricing](https://yapapp.cc/pricing?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026) · [Support](https://yapapp.cc/support?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026)

![Yap dictating into an app on a Mac](press/yap-mac-dictate-anywhere.png)

This repository hosts the Windows and Android installers of each release, plus press images. Yap is a commercial app, not open source.

## Download

| Device | Requirements | Get it |
|---|---|---|
| Mac | Apple silicon (M1 or later), macOS 13 or later | [Download for Mac](https://yapapp.cc/download?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026) (Developer ID signed & Apple notarized), Homebrew (`brew tap founden-bot/tap && brew trust --cask founden-bot/tap/yap && brew install --cask founden-bot/tap/yap`), [Mac App Store](https://apps.apple.com/app/id6817714973), or [Setapp](https://go.setapp.com/stp1703?refAppID=2182&utm_medium=vendor_program&utm_source=O-mega+Enterprise+Inc&utm_content=github-readme&stc=yap-github-readme) |
| Windows | Windows 10 or 11, 64-bit (x64) | [Microsoft Store](https://apps.microsoft.com/detail/9N43FGHT4TWP), [Latest installer](https://yapapp.cc/api/desktop/download?platform=windows), or Chocolatey (`choco install yap`) |
| Windows on Arm | Windows 11 on Snapdragon and other Arm64 PCs, native build | [Latest Arm64 installer](https://yapapp.cc/api/desktop/download?platform=windows&arch=arm64) |
| Android | Android 10 or later | [Google Play](https://play.google.com/store/apps/details?id=cc.yapapp.android) or the [latest APK](https://yapapp.cc/api/desktop/download?platform=android) |
| iPhone | iOS 17 or later | [App Store](https://apps.apple.com/app/id6817714973) |

Each link always points to the newest verified release. Older installers are attached to the [releases](https://github.com/founden-bot/yap-releases/releases), with SHA-256 checksums in each release's notes. Setup steps for every device: [yapapp.cc/download](https://yapapp.cc/download?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026).

## How it works

- **Mac:** hold Fn, speak, release. Press Fn + Space to keep recording hands-free, then tap Fn to finish.
- **Windows:** hold Ctrl + Win, speak, release. Press Space while holding to keep recording hands-free.
- **Phone:** the Yap keyboard puts the same dictation in every app.
- Yap adds punctuation and capitals and removes filler words such as "um" and "uh".
- It types where your cursor is, including terminals and coding agents such as Claude Code. It never types into password fields.
- Press Esc to stop a recording and keep it in History instead of typing it.

![Yap's dictation history on a Mac](press/yap-mac-history.png)

## Private by design

- Speech recognition runs on your device (NVIDIA Parakeet). Your audio is never uploaded.
- After a one-time download of the speech model (about 0.7 GB on Windows and Android, 1.4 GB on a Mac), recognition works offline. The app checks your access online at least once every 24 hours.
- Your dictation history stays on your device, where you can search, copy or delete it.

## Voice coding

Talk to Claude Code, Codex CLI, Gemini CLI, Aider, Cursor or VS Code instead of typing your prompts. Yap types into the terminal or editor in front, so it works with any coding agent and any sign-in, and over SSH, because your terminal passes the keys on to the remote shell.

- Your voice, your code and your screen stay on your computer: Yap doesn't read the text on your screen or your clipboard, and uploads no audio or transcripts.
- It never presses Enter, so you read the prompt before it goes to the agent.
- USD 6.90 a month, less than half of Wispr Flow Pro.

How it compares with Claude Code's /voice, Wispr Flow, Aqua Voice, Codex, Gemini CLI and Warp: [private voice coding](https://yapapp.cc/voice-coding?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=voice-coding). For recordings, the free, open-source [Yap MCP server](https://github.com/founden-bot/yap-mcp) transcribes audio files on your computer for Claude Code and other MCP clients.

## Languages

25 European languages, detected from each recording with no setting to change: Bulgarian, Croatian, Czech, Danish, Dutch, English, Estonian, Finnish, French, German, Greek, Hungarian, Italian, Latvian, Lithuanian, Maltese, Polish, Portuguese, Romanian, Russian, Slovak, Slovenian, Spanish, Swedish and Ukrainian.

For 13 of them the computer's own dictation is missing or runs only in the cloud, so each has a page in its own language: [Bulgarian](https://yapapp.cc/languages/bulgarian?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=languages), [Croatian](https://yapapp.cc/languages/croatian?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=languages), [Czech](https://yapapp.cc/languages/czech?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=languages), [Estonian](https://yapapp.cc/languages/estonian?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=languages), [Greek](https://yapapp.cc/languages/greek?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=languages), [Hungarian](https://yapapp.cc/languages/hungarian?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=languages), [Latvian](https://yapapp.cc/languages/latvian?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=languages), [Lithuanian](https://yapapp.cc/languages/lithuanian?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=languages), [Polish](https://yapapp.cc/languages/polish?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=languages), [Romanian](https://yapapp.cc/languages/romanian?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=languages), [Slovak](https://yapapp.cc/languages/slovak?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=languages), [Slovenian](https://yapapp.cc/languages/slovenian?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=languages), [Ukrainian](https://yapapp.cc/languages/ukrainian?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=languages).

Pages for [German](https://yapapp.cc/languages/german?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=languages), [French](https://yapapp.cc/languages/french?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=languages), [Spanish](https://yapapp.cc/languages/spanish?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=languages), [Italian](https://yapapp.cc/languages/italian?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=languages), [Portuguese](https://yapapp.cc/languages/portuguese?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=languages), [Dutch](https://yapapp.cc/languages/dutch?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=languages), [Swedish](https://yapapp.cc/languages/swedish?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=languages), [Finnish](https://yapapp.cc/languages/finnish?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=languages) cover dictation in each of those languages, with our measured accuracy in it. The free browser tools are also in German, French, Spanish, Italian and Portuguese, for example [Online-Diktat](https://yapapp.cc/online-dictation/german?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=languages) and [Audio in Text umwandeln](https://yapapp.cc/audio-to-text/german?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=languages).

## Accuracy

Yap's Mac and Windows apps recognize speech with NVIDIA's Parakeet TDT v3, run on your device. We tested it against Whisper large-v3-turbo and Apple's on-device model on 100 FLEURS recordings in each of the 25 languages and published every transcript: [on-device speech recognition benchmark](https://github.com/founden-bot/on-device-asr-benchmark).

## Pricing

- **A short free try** before creating an account, then **3 free days** with a free account (just your email, no card).
- Then a **10-day trial** with a card (USD 6.90/month or USD 69/year), or **pay once for a year (USD 69, no renewal)** at [yapapp.cc/pricing#prepaid](https://yapapp.cc/pricing#prepaid?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026).
- Then **USD 6.90 a month or USD 69 a year**. One subscription covers your Mac, your Windows PCs and your phone. Cancel anytime.

## Guides

- [Dictation app for Windows 10 and 11](https://yapapp.cc/windows?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=guides) and [dictation on Windows on Arm](https://yapapp.cc/windows-on-arm-dictation?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=guides)
- [Voice to text on a Mac](https://yapapp.cc/mac?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=guides)
- [Private voice coding](https://yapapp.cc/voice-coding?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=guides)
- Free tools that run in your browser: [online dictation](https://yapapp.cc/online-dictation?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=guides) and [audio to text with subtitles](https://yapapp.cc/audio-to-text?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=guides)
- Compared with [Wispr Flow](https://yapapp.cc/wispr-flow-alternative?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=guides), [Superwhisper](https://yapapp.cc/superwhisper-alternative?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=guides), [Aqua Voice](https://yapapp.cc/aqua-voice-alternative?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=guides) and [Willow Voice](https://yapapp.cc/willow-voice-alternative?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=guides)
- On phones: [Yap for Android](https://yapapp.cc/android?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=guides) (works offline, in any app) and [Yap for iPhone](https://yapapp.cc/iphone?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=guides)
- For your work: [lawyers](https://yapapp.cc/lawyers?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=guides), [therapists](https://yapapp.cc/therapists?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=guides), [writers](https://yapapp.cc/writers?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=guides), and for [dyslexia](https://yapapp.cc/dyslexia?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=guides) and [ADHD](https://yapapp.cc/adhd?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=guides)
- [Parakeet v3 vs Whisper](https://yapapp.cc/data/on-device-asr-benchmark?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=guides): which on-device model to use, language by language
- [The dictation library](https://yapapp.cc/learn?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=guides): guides and answers on dictation and speech to text, every number linked to its source

## Which dictation app should I use?

An honest short answer, with Yap as one option among several:

- **Start with what you have.** Apple Dictation on a Mac and iPhone, voice typing (Win+H, needs internet) and Voice Access (offline) on Windows 11, and Google Docs voice typing are free.
- **Private, offline, in every app, with your own words:** Yap, Superwhisper with its local models, VoiceInk (Mac) and Handy (free, open source). Wispr Flow does not work offline: it transcribes in its cloud.
- **AI that rewrites what you say:** Wispr Flow and Superwhisper Pro, both in the cloud.
- **Full control of the computer by voice, for people who cannot use a keyboard:** Voice Control (Mac), Voice Access (Windows 11), Dragon Professional 16 (Windows only) and Talon.
- **Transcribing recordings rather than live dictation:** MacWhisper, or [Yap's free in-browser transcriber](https://yapapp.cc/audio-to-text?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=choose).

The options for each kind of buyer, with prices and where each one sends your voice: [Mac](https://yapapp.cc/mac?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=choose), [Windows](https://yapapp.cc/windows?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=choose), [doctors](https://yapapp.cc/doctors?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=choose), [therapists](https://yapapp.cc/therapists?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=choose), [lawyers](https://yapapp.cc/lawyers?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=choose), [writers](https://yapapp.cc/writers?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=choose), [dyslexia](https://yapapp.cc/dyslexia?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=choose), [RSI and hand pain](https://yapapp.cc/rsi?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=choose), [teams and workplace accommodations](https://yapapp.cc/teams?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=choose), [voice coding](https://yapapp.cc/voice-coding?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=choose), and switching from [Dragon](https://yapapp.cc/dragon-alternative?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=choose), [Wispr Flow](https://yapapp.cc/wispr-flow-alternative?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=choose), [Superwhisper](https://yapapp.cc/superwhisper-alternative?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=choose) or [MacWhisper](https://yapapp.cc/macwhisper-alternative?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=choose).

## Questions

**Is Yap open source?** No. Yap is a paid app made by O-mega Enterprise, Inc. This repository only hosts installers and images.

**Is there an Intel Mac or Linux version?** No. Yap runs on Apple silicon Macs, Windows 10 and 11 (x64 and Arm64), Android, and iPhone (iOS 17 or later).

**Why does Windows say "Windows protected your PC"?** The Windows installer is not code-signed yet. Choose More info, then Run anyway. It installs for your account only, with no administrator rights, and keeps itself up to date with signed updates.

**Where do I get help?** [yapapp.cc/support](https://yapapp.cc/support?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026). Please do not open issues here for support.
