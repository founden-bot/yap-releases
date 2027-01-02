# Yap: offline dictation app for Mac, Windows, iPhone and Android

**Languages:** [English](README.md) · [Deutsch (DACH / DSGVO)](README.de.md) · [Português (Brasil & Portugal / LGPD)](README.pt-BR.md)


Hold a key, speak, and let go. Yap types what you said, with punctuation, into the app you are using: email, documents, chat, browsers, terminals and coding agents. The speech model runs on your computer. Once setup finishes you can turn off Wi-Fi and dictate without uploading recordings. No AI rewrites your sentences.

**Price:** buy it once for $129 ($99 until January 7, 2027), or pay $6.90 a month or $69 a year ($49 first year until January 7, 2027). One plan covers Mac, Windows, iPhone and Android. You can dictate for two minutes before making an account, then use it free for three days with your email and no card.

**[Download Yap](https://yapapp.cc/download?utm_source=github&utm_medium=readme&utm_campaign=github-readme-dec2026)** · **[Hotkey Setup (/setup)](https://yapapp.cc/setup?utm_source=github&utm_medium=readme&utm_campaign=q1-2027&utm_content=setup)** · **[Yap vs whisper.cpp / mlx-whisper](https://yapapp.cc/mac-cli-dictation?utm_source=github&utm_medium=readme&utm_campaign=q1-2027&utm_content=cli)** · **[Releases & Atom/JSON Feeds](https://yapapp.cc/releases?utm_source=github&utm_medium=readme&utm_campaign=q1-2027&utm_content=releases)** · **[Verify Privacy & Workflow](https://yapapp.cc/verify?utm_source=github&utm_medium=readme&utm_campaign=github-readme-dec2026&utm_content=verify)** · **[Try Offline Browser Demo](https://yapapp.cc/audio-to-text?utm_source=github&utm_medium=readme&utm_campaign=github-readme-dec2026&utm_content=demo)** · **[3-Year Savings Calculator](https://yapapp.cc/calculator?utm_source=github&utm_medium=readme&utm_campaign=github-readme-dec2026&utm_content=calculator)** · [Role Playbooks](https://yapapp.cc/playbooks?utm_source=github&utm_medium=readme&utm_campaign=github-readme-dec2026&utm_content=playbooks) · **[Buy for life ($99 until January 7, then $129)](https://yapapp.cc/pricing?utm_source=github&utm_medium=readme&utm_campaign=github-readme-dec2026&utm_content=lifetime#prepaid)** · [Support](https://yapapp.cc/support?utm_source=github&utm_medium=readme&utm_campaign=github-readme-dec2026)

![Yap dictating into an app on a Mac](press/yap-mac-dictate-anywhere.png)

This repository hosts the Windows and Android installers of each release, plus press images. Yap is a commercial app, not open source.

## Try a sentence before switching

[Run the English browser test](https://yapapp.cc/offline-test?utm_source=github&utm_medium=readme&utm_campaign=mac_offline_test&utm_content=releases-clip). Load the model, disconnect Wi-Fi and Ethernet, then say a new sentence or choose a short clip. Check what it heard before reconnecting. The desktop app uses a different model, so repeat the test in your editor after installing.

Moving from Dragon? [Preview a Dragon TXT word list](https://yapapp.cc/switch?from=dragon&utm_source=github&utm_medium=readme&utm_campaign=dragon_switch&utm_content=releases#word-list) with the sample first. Check uncommon names and spellings before you export. Voice commands and your trained speech profile stay in Dragon.

## Switching from a dictation or meeting subscription on Mac

If you use Wispr Flow for typing, try dictating a name, a date and a correction into Notes with the network off. Check whether you need rewriting. If you use Otter or Granola, test a meeting first with everyone’s permission. The Mac app records the microphone. It misses the other side of a call in headphones and gives you a transcript without meeting summaries.

[Get the Apple Silicon download or buy the one-time licence](https://yapapp.cc/mac?utm_source=github&utm_medium=readme&utm_campaign=mac_offline_test&utm_content=yap-releases). Open the app, finish setup, click in Notes, hold Fn while speaking and let go to type.

### Testing the Mac download with networking blocked

On 2026-12-28 we checked the signature and checksum of version 0.7.95, loaded its speech model and restarted the recognizer in a process with networking denied. A web request that worked before the block failed inside it. The recognizer transcribed a synthetic voice saying “We moved the planning meeting to Friday morning.” This checks the speech engine only. Setup, licensing and updates still use the internet. [Read the test code](https://github.com/founden-bot/yap-checks/blob/02e258ebdf72db2328ce578bc82cfef6e6321951/engine.mjs) or [check the run](https://github.com/founden-bot/yap-checks/actions/runs/52412313586).

## Confidential & Privacy-Bound Practices (Airplane Mode & Zero-Cloud Proof)

Built for clinicians, therapists, lawyers, journalists, academic researchers, and CPAs who cannot upload client audio to cloud transcription services or hybrid cloud LLM rewriters:

- [Transcribe a non-sensitive meeting clip in your browser](https://yapapp.cc/audio-to-text?utm_source=github&utm_medium=readme&utm_campaign=mac_offline_test&utm_content=yap-releases) before installing. The browser and Mac app use different speech models. See the [privacy guide](https://yapapp.cc/offline-transcription?utm_source=github&utm_medium=readme&utm_campaign=privacy-hub-dec2026).
- **Printable IT & Compliance Procurement One-Pagers (HIPAA / GDPR / ABA Rule 1.6 / IRB / Source Protection / IRC 7216):**
  - [Medical & Clinics](https://yapapp.cc/procurement/medical?utm_source=github&utm_medium=readme&utm_campaign=windows_offline&utm_content=kit-medical)
  - [Therapists & Psychologists](https://yapapp.cc/procurement/therapy?utm_source=github&utm_medium=readme&utm_campaign=windows_offline&utm_content=kit-therapy)
  - [Lawyers & Law Firms](https://yapapp.cc/procurement/legal?utm_source=github&utm_medium=readme&utm_campaign=windows_offline&utm_content=kit-legal)
  - [Journalists & Newsrooms](https://yapapp.cc/procurement/journalism?utm_source=github&utm_medium=readme&utm_campaign=windows_offline&utm_content=kit-journalism)
  - [Academic & IRB Researchers](https://yapapp.cc/procurement/research?utm_source=github&utm_medium=readme&utm_campaign=windows_offline&utm_content=kit-research)
  - [CPAs & Tax Practices](https://yapapp.cc/procurement/accounting?utm_source=github&utm_medium=readme&utm_campaign=windows_offline&utm_content=kit-accounting)
  - [Engineering & InfoSec](https://yapapp.cc/procurement/engineering?utm_source=github&utm_medium=readme&utm_campaign=windows_offline&utm_content=kit-engineering)
- **Direct Self-Serve Solo & Multi-Seat Practice Licensing (Stripe, Instant VAT/EIN Invoice):** Solo Lifetime ($99 until Jan 7, 2027; $129 regular), Annual ($49 1st yr / $69/yr with 10-day trial), One-Month Pass ($9 once), or **Team Lifetime Bundles** (3 seats $267, 5 seats $395, 10 seats $690 paid once with transferable `YAP-XXXX` codes and 30-day refunds on unused seats) at [yapapp.cc/offline-transcription#buy](https://yapapp.cc/offline-transcription#buy) and [yapapp.cc/teams/lifetime](https://yapapp.cc/teams/lifetime).
- **Zero-Server Mac Editions:** The Mac App Store edition makes no account or licence calls to our servers, and the Setapp edition sends our servers nothing at all.
- **Machine-Readable Compliance & Benchmark Dossiers:** [Zero-Cloud Proof (.md)](https://yapapp.cc/resources/offline-transcription-zero-cloud-proof.md) · [llms.txt](https://yapapp.cc/llms.txt) · [llms-full.txt](https://yapapp.cc/llms-full.txt)

## Download

| Device | Requirements | Get it |
|---|---|---|
| Mac | Apple silicon (M1 or later), macOS 13 or later | [Download for Mac](https://yapapp.cc/download?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026) (Developer ID signed & Apple notarized), Homebrew (`brew tap founden-bot/tap && brew trust --cask founden-bot/tap/yap && brew install --cask founden-bot/tap/yap`), [Mac App Store](https://apps.apple.com/app/id6817714973), or [Setapp](https://setapp.com/apps/yap) |
| Windows | Windows 10 or 11, 64-bit (x64) | [Microsoft Store](https://apps.microsoft.com/detail/9N43FGHT4TWP), [Latest installer](https://yapapp.cc/api/desktop/download?platform=windows), or Chocolatey (`choco install yap`) |
| Windows on Arm | Windows 11 on Snapdragon and other Arm64 PCs, native build | [Latest Arm64 installer](https://yapapp.cc/api/desktop/download?platform=windows&arch=arm64) |
| Android | Android 10 or later, at least 3 GB of memory | [Google Play](https://play.google.com/store/apps/details?id=cc.yapapp.android) or the [latest APK](https://yapapp.cc/api/desktop/download?platform=android) |
| iPhone | iOS 17 or later | [App Store](https://apps.apple.com/app/id6817714973) |

Each link always points to the newest verified release. Older installers are attached to the [releases](https://github.com/founden-bot/yap-releases/releases), with SHA-256 checksums in each release's notes. Setup steps for every device: [yapapp.cc/download](https://yapapp.cc/download?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026).

### Test Windows dictation in Notepad

Open [Yap for Windows](https://yapapp.cc/windows?utm_source=github&utm_medium=readme&utm_campaign=windows_offline&utm_content=yap-releases) and choose the Microsoft Store for a signed install. If you use the direct installer, choose x64 or Arm64 for your PC. Keep the app open and online for the initial speech download (about 0.7 GB). At “Your first sentence”, hold Ctrl + Win, speak, then release both keys.

On December 29, 2026, we checked the public x64 installer (0.7.94) on a fresh Windows machine. After setup, we restored the original app files and blocked outbound connections for Yap and its helpers in Windows Firewall. A synthetic microphone dictated “Please review the contract and check the invoice before Friday.” into Notepad. We checked the full text, including punctuation. [Run and output](https://github.com/founden-bot/yap-checks/actions/runs/52420245889) · [Test code](https://github.com/founden-bot/yap-checks/blob/1fff986db772b73acd64b6ba230d0c38417cdb96/check.ps1)

To repeat the check yourself, disconnect Wi-Fi and Ethernet and try a fictional note in a blank Notepad window. On [Android with Google Play](https://yapapp.cc/android?utm_source=github&utm_medium=readme&utm_campaign=windows_offline&utm_content=yap-releases), finish the speech download, turn off Wi-Fi and mobile data, then tap the microphone, speak and tap the check mark during setup.

The automated test covers the Windows download only. An editor can still sync the text later. Setup and licence checks require a connection. [Compare Pro and Lifetime for Windows and Android](https://yapapp.cc/pricing?utm_source=github&utm_medium=readme&utm_campaign=windows_offline&utm_content=yap-releases#prepaid).

## How it works

- **Mac:** hold Fn, speak, release. Press Fn + Space to keep recording hands-free, then tap Fn to finish.
- **Windows:** hold Ctrl + Win, speak, release. Press Space while holding to keep recording hands-free.
- **Phone:** the Yap keyboard puts the same dictation in every app.
- Yap adds punctuation and capitals and removes filler words such as "um" and "uh".
- It types where your cursor is, including terminals and coding agents such as Claude Code. It never types into password fields.
- Press Esc to stop a recording and keep it in History instead of typing it.
- **Words (custom vocabulary, v0.7.89+):** teach Yap project names, API symbols, medical terms, or colleague names locally (`custom-words.json`).
- **Long record (v0.7.92+):** record meetings, lectures, or interviews up to 4 hours locally with zero audio upload.
- **Try the engine first with zero install:** drop any audio clip into [yapapp.cc/audio-to-text](https://yapapp.cc/audio-to-text?utm_source=github&utm_medium=readme&utm_campaign=github-readme-dec2026&utm_content=demo) right in your browser, or run your 3-year cost comparison in the [Dictation Speed & Savings Calculator](https://yapapp.cc/calculator?utm_source=github&utm_medium=readme&utm_campaign=github-readme-dec2026&utm_content=calculator).

![Yap's dictation history on a Mac](press/yap-mac-history.png)

## Private by design

- **Verify before downloading:** Check your exact role (clinician/HIPAA, lawyer/ABA Rule 1.6, CPA/IRC 7216, developer/NDA, IT/DPO), OS, network rules, outbound host allowlist, SHA-256 commands, and browser connection details at [yapapp.cc/verify](https://yapapp.cc/verify?utm_source=github&utm_medium=readme&utm_campaign=github-readme-dec2026&utm_content=privacy).

- Speech recognition runs on your device (NVIDIA Parakeet). Your audio is never uploaded.
- After setup and the one-time speech model download, dictation runs on your device. The direct Mac and Windows downloads can work offline for up to 24 hours from their last successful access check while your plan, trial or free days are active. Buying Yap through Setapp uses your Setapp subscription with no separate Yap account.
- Your dictation history stays on your device, where you can search, copy or delete it.

## Voice coding

Talk to Claude Code, Codex CLI, Gemini CLI, Aider, Cursor or VS Code instead of typing your prompts. Yap types into the terminal or editor in front, so it works with any coding agent and any sign-in, and over SSH, because your terminal passes the keys on to the remote shell.

- Your voice, your code and your screen stay on your computer: Yap doesn't read the text on your screen or your clipboard, and uploads no audio or transcripts.
- It never presses Enter, so you read the prompt before it goes to the agent.
- USD 6.90 a month, less than half of Wispr Flow Pro.

How it compares with Claude Code's /voice, Wispr Flow, Aqua Voice, Codex, Gemini CLI and Warp: [private voice coding](https://yapapp.cc/voice-coding?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=voice-coding). For recordings, the free, open-source [Yap MCP server](https://github.com/founden-bot/yap-mcp) transcribes audio files on your computer for Claude Code and other MCP clients.

## Languages

25 European languages, detected from each recording with no setting to change: Bulgarian, Croatian, Czech, Danish, Dutch, English, Estonian, Finnish, French, German, Greek, Hungarian, Italian, Latvian, Lithuanian, Maltese, Polish, Portuguese, Romanian, Russian, Slovak, Slovenian, Spanish, Swedish and Ukrainian.

[Compare dictation language support](https://yapapp.cc/languages?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=languages) for Yap, Apple Dictation and Windows voice typing, with on-device availability and test results. The browser tools include [online dictation](https://yapapp.cc/online-dictation?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=languages) and [audio to text](https://yapapp.cc/audio-to-text?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=languages).

## Accuracy

Yap's Mac and Windows apps recognize speech with NVIDIA's Parakeet TDT v3, run on your device. We tested it against Whisper large-v3-turbo and Apple's on-device model on 100 FLEURS recordings in each of the 25 languages and published every transcript: [on-device speech recognition benchmark](https://github.com/founden-bot/on-device-asr-benchmark).

## Pricing

- **Pay once, no subscription:** [Yap Pro for life](https://yapapp.cc/pricing?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=lifetime#prepaid) costs USD 129, or USD 99 until January 7, 2027, on Mac, Windows, iPhone and Android, with 30 days to get your money back. One year that does not renew costs USD 69.
- **Direct from yapapp.cc:** A short try, then 3 free days after you create an account with your email. Start a 10-day trial with a card before the first payment. After the trial, pay USD 6.90 a month or USD 69 a year (New Year 2027 offer: USD 49 for the first year through January 7, applied automatically at checkout). One direct plan covers Mac, Windows, iPhone and Android.
- **Multi-Seat Team Lifetime Bundles (pay once, zero renewals):** [Self-serve 3, 5, and 10+ seat lifetime packs on Stripe](https://yapapp.cc/teams/lifetime?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=teams#order) ($267 for 3 seats, $395 for 5 seats, $690 for 10 seats once with Stripe VAT/EIN invoice and transferable YAP-XXXX codes) plus [printable IT, HIPAA, GDPR & ABA Rule 1.6 procurement kits and 3-year TCO calculator](https://yapapp.cc/procurement?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=procurement).
- **Voice-to-Prompt Workflow Library & Open-Source Developer Kit:** [16 silent offline voice-to-prompt blueprints](https://yapapp.cc/workflows?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=workflows) and [founden-bot/offline-voice-coding-kit](https://github.com/founden-bot/offline-voice-coding-kit) (Claude Code, Cursor, Obsidian, Raycast script commands, Words packs, and local-vs-cloud latency/privacy benchmarks).
- **2027 guide & machine-readable dossier:** [Best offline dictation apps for 2027](https://yapapp.cc/blog/best-offline-dictation-apps-2027) · [Full specs & benchmarks (llms-full.txt)](https://yapapp.cc/llms-full.txt).
- **Setapp:** The standalone Mac edition is sold separately by Setapp from USD 6.90 a month. The Apple editions also offer purchases through the App Store.

## Guides

- [Dictation app for Windows 10 and 11](https://yapapp.cc/windows?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=guides) and [dictation on Windows on Arm](https://yapapp.cc/windows-on-arm-dictation?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=guides)
- [Voice to text on a Mac](https://yapapp.cc/mac?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=guides)
- [Private voice coding](https://yapapp.cc/voice-coding?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=guides)
- Free tools that run in your browser: [online dictation](https://yapapp.cc/online-dictation?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=guides) and [audio to text with subtitles](https://yapapp.cc/audio-to-text?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=guides)
- Compared with [Wispr Flow](https://yapapp.cc/wispr-flow-alternative?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=guides), [Superwhisper](https://yapapp.cc/superwhisper-alternative?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=guides) and [Aqua Voice](https://yapapp.cc/aqua-voice-alternative?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=guides). Apps that run Parakeet: [Parakeet dictation apps](https://yapapp.cc/parakeet-dictation-apps?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=guides)
- On phones: [Yap for Android](https://yapapp.cc/android?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=guides) (works offline, in any app) and [Yap for iPhone](https://yapapp.cc/iphone?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=guides)
- For your work: [lawyers](https://yapapp.cc/lawyers?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=guides), [therapists](https://yapapp.cc/therapists?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=guides), [writers](https://yapapp.cc/writers?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=guides), and for [dyslexia](https://yapapp.cc/dyslexia?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=guides) and [ADHD](https://yapapp.cc/adhd?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=guides)
- [Parakeet v3 vs Whisper](https://yapapp.cc/data/on-device-asr-benchmark?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=guides): which on-device model to use, language by language
- [The dictation library](https://yapapp.cc/learn?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=guides): guides and answers on dictation and speech to text, every number linked to its source

## Which dictation app should I use?

An honest short answer, with Yap as one option among several:

- **Start with what you have.** Apple Dictation on a Mac and iPhone, voice typing (Win+H, needs internet) and Voice Access (offline) on Windows 11, and Google Docs voice typing are free.
- **Private, offline, in every app, with your own words:** Yap, Superwhisper with its local models, VoiceInk (Mac) and Handy (free, open source). Wispr Flow does not work offline: it transcribes in its cloud.
- **AI that rewrites what you say:** Wispr Flow uses the cloud. Superwhisper offers both cloud and on-device language models. Check the speech model and the rewriting model separately if you need both to run offline.
- **Full control of the computer by voice, for people who cannot use a keyboard:** Voice Control (Mac), Voice Access (Windows 11), Dragon Professional 16 (Windows only) and Talon.
- **Transcribing recordings rather than live dictation:** MacWhisper, or [Yap's free in-browser transcriber](https://yapapp.cc/audio-to-text?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=choose).

The options for each kind of buyer, with prices and where each one sends your voice: [Mac](https://yapapp.cc/mac?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=choose), [Windows](https://yapapp.cc/windows?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=choose), [doctors](https://yapapp.cc/doctors?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=choose), [therapists](https://yapapp.cc/therapists?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=choose), [lawyers](https://yapapp.cc/lawyers?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=choose), [writers](https://yapapp.cc/writers?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=choose), [dyslexia](https://yapapp.cc/dyslexia?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=choose), [RSI and hand pain](https://yapapp.cc/rsi?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=choose), [teams and workplace accommodations](https://yapapp.cc/teams?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=choose), [voice coding](https://yapapp.cc/voice-coding?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=choose), and switching from [Dragon](https://yapapp.cc/dragon-alternative?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=choose), [Wispr Flow](https://yapapp.cc/wispr-flow-alternative?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=choose), [Superwhisper](https://yapapp.cc/superwhisper-alternative?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=choose) or [MacWhisper](https://yapapp.cc/macwhisper-alternative?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026&utm_content=choose).

## Questions

**Can I buy Yap without a subscription?** Yes. Yap Pro for life is one payment: USD 129, or USD 99 until January 7, 2027. It covers Mac, Windows, iPhone and Android.

**Which speech model does Yap use?** NVIDIA Parakeet TDT 0.6B v3 on Mac and Windows, run on your own computer. It recognizes 25 European languages by itself.

**Is Yap open source?** No. Yap is a paid app made by O-mega Enterprise, Inc. This repository only hosts installers and images.

**Is there an Intel Mac or Linux version?** The desktop app runs on Apple silicon Macs, Windows 10 and 11 on x64, and Windows 11 on Arm64. There are also iPhone and Android editions.

**Why does Windows say "Windows protected your PC"?** The Windows installer is not code-signed yet. Choose More info, then Run anyway. It installs for your account only, with no administrator rights, and keeps itself up to date with signed updates.

**How can I check that dictation works offline?** Finish setup and download the speech model, then disconnect from the network and start a fresh dictation into a local document. Confirm that your words appear before reconnecting. On Windows 11, Voice Access can also dictate after you download a language pack. The Win+H voice typing tool requires internet.

**Can I teach Yap names or technical terms?** Open Words on a supported edition and enter the term as you want it written. See [custom vocabulary availability](https://yapapp.cc/custom-vocabulary?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026) for the editions that have Words. The list is stored on the device where you add it.

**Where do I get help?** [yapapp.cc/support](https://yapapp.cc/support?utm_source=github&utm_medium=readme&utm_campaign=github-readme-oct2026). Please do not open issues here for support.

## Open-Source Integrations & Editor Plugins (100% Local)

- **Official MCP Registry (`cc.yapapp/yap` v1.1.0) & VS Code / Cursor VSIX:** [founden-bot/yap-mcp](https://github.com/founden-bot/yap-mcp) (`yap.mcpb` for Claude Desktop, `yap-mcp-1.1.0.vsix` for VS Code/Cursor/Windsurf, Claude Code plugin skill `sync-codebase-words`).
- **Mac Launchers & Accessibility Automation:** [Raycast Store (`yap-dictation`)](https://raycast.com/yapapp/yap-dictation) · [Alfred v1.1.0 Workflow](https://github.com/founden-bot/alfred-yap-dictation) · [Hammerspoon `YapDictation.spoon`, PopClip Extension, Neovim `lazy.nvim` & 1-Command Words CLI (`offline-voice-coding-kit` v1.2.0)](https://github.com/founden-bot/offline-voice-coding-kit/releases/tag/v1.2.0).
- **Writers & Knowledge Apps:** [Obsidian Community Plugin](https://github.com/founden-bot/yap-obsidian) · [SiYuan Bazaar Plugin](https://github.com/founden-bot/yap-siyuan) · [Zotero 7-10 Plugin](https://github.com/founden-bot/yap-zotero) · [Logseq Plugin](https://github.com/founden-bot/yap-logseq) · [JetBrains Marketplace Plugin](https://plugins.jetbrains.com/plugin/36505-yap-private-voice-coding).

## Real Product Walkthrough Demos (Recorded on Apple Silicon Mac)

- **[Watch Demo 1 (57s MP4): Offline Voice Coding, Live Local Browser Transcription & 3-Year Savings Calculator](https://github.com/founden-bot/offline-voice-coding-kit/releases/download/v1.2.0/yap-offline-voice-coding-mac-demo.mp4) ([Watch on YouTube](https://youtu.be/LyuFIJhJ3Yo))**
- **[Watch Demo 2 (60s MP4): Private Offline Dictation for Writers, Clinicians, HIPAA/GDPR Teams & Zero-Login Stripe Checkout](https://youtu.be/-yBC3hoR2hU) ([MP4 download](https://github.com/founden-bot/offline-voice-coding-kit/releases/download/v1.2.0/yap-private-mac-dictation-teams-demo.mp4))**

## Back-to-Work 2027 & Offline Transcription

- **Back-to-Work 2027 Setup & Offers (Mac, Windows, iPhone, Android):** [yapapp.cc/back-to-work](https://yapapp.cc/back-to-work?utm_source=github&utm_medium=readme&utm_campaign=yap-releases) ($49 first year, $99 one-time Lifetime, or free 14-day trial with 2 minutes free before creating an account)
- **Free In-Browser Offline Audio Transcription (zero upload, speaker labels):** [yapapp.cc/offline-transcription](https://yapapp.cc/offline-transcription?utm_source=github&utm_medium=readme&utm_campaign=yap-releases)

## January 2027 Windows, Mac & Localized EUR/BRL Resources

- **Windows 10/11 offline dictation & Win+H / Voice Access fix guide:** https://yapapp.cc/windows-dictation-not-working (machine-readable catalog: https://yapapp.cc/windows-dictation.json)
- **Interactive Mac & Windows hotkey onboarding & conflict checker (Fn, Ctrl+Win, Right Alt, F9, ISO keyboards):** https://yapapp.cc/setup
- **Free zero-upload browser audio transcriber (60 min/file free, up to 2 GB, 99 languages):** https://yapapp.cc/audio-to-text (catalog: https://yapapp.cc/audio-to-text.json)
- **Privacy-first workflows:** https://yapapp.cc/engineers , https://yapapp.cc/executives , https://yapapp.cc/mac-dictation.json
- **Localized European & Brazilian Windows/Mac pages (direct EUR/BRL Stripe checkout, 10-day trial, Lifetime, 3/5-seat Team Lifetime):** [DE](https://yapapp.cc/de/windows) | [FR](https://yapapp.cc/fr/windows) | [NL](https://yapapp.cc/nl/windows) | [ES](https://yapapp.cc/es/windows) | [IT](https://yapapp.cc/it/windows) | [PT](https://yapapp.cc/pt/windows) | [Teams](https://yapapp.cc/teams/lifetime)
