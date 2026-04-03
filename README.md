 # 60DB Macos  Flow

  **AI-Powered Voice Dictation & Meeting Notes — Desktop App for macOS**

  60DB Flow is a native desktop application that brings voice-to-text dictation and AI-powered meeting recording to your
  workflow. It runs as a system tray app and works globally across all applications.

  ---

  ## Features

  - **Voice Dictation** — Hold `Ctrl + Cmd` to record, release to transcribe and auto-paste into the active text field.
  Context-aware formatting adapts to chats, emails, and code editors.
  - **Meeting Recording** — Auto-detects active meetings on 15+ platforms (Zoom, Google Meet, Teams, Webex, Slack, Discord, and
  more) across 6 browsers (Chrome, Safari, Arc, Brave, Edge, Firefox). Records mic + system audio and generates AI notes with
  summaries, key points, action items, and decisions.
  - **Custom Dictionary** — Define word replacements for accurate transcription.
  - **Snippets** — Text expansion shortcuts for frequently used phrases.
  - **Writing Style Preferences** — Tone, auto-capitalize, auto-punctuate, contractions, and abbreviation expansion.
  - **Dark / Light Theme**
  - **Auto-start at Login**

  ---

  ## Download & Install (macOS)

  ### Option 1 — Download the DMG

  1. Go to the [Releases](../../releases) page.
  2. Download the latest `60db-flow_x.x.x_x64.dmg` file.
  3. Double-click the downloaded `.dmg` file.
  4. Drag **60DB Flow** into the **Applications** folder.
  5. Open **60DB Flow** from your Applications folder (or Spotlight).

  ### First Launch — macOS Gatekeeper

  Since the app is not signed with an Apple Developer certificate, macOS may block the first launch. To bypass:

  1. Go to **System Settings > Privacy & Security**.
  2. Scroll down and click **"Open Anyway"** next to the security warning.
  3. Or right-click the app > **Open** > click **Open** in the dialog.

  ### Required Permissions

  On first launch, the app will guide you through granting these permissions:

  | Permission | Why It's Needed |
  |---|---|
  | **Microphone** | Voice dictation and meeting recording |
  | **Accessibility** | Global hotkeys and auto-paste into other apps |
  | **Screen Recording** | Meeting detection (reads browser tab titles) |

  ---

  ## Building from Source


 
  ---
  Tech Stack

  ┌────────────────┬─────────────────────────────────────────────┐
  │     Layer      │                 Technology                  │
  ├────────────────┼─────────────────────────────────────────────┤
  │ Frontend       │ React 19, Vite 7, Tailwind CSS 4            │
  ├────────────────┼─────────────────────────────────────────────┤
  │ Desktop Shell  │ Tauri 2 (Rust)                              │
  ├────────────────┼─────────────────────────────────────────────┤
  │ Audio Capture  │ cpal (mic), ScreenCaptureKit (system audio) │
  ├────────────────┼─────────────────────────────────────────────┤                                                              
  │ STT / AI Notes │ 60DB API (api.60db.ai)                      │
  ├────────────────┼─────────────────────────────────────────────┤                                                              
  │ Database       │ SQLite                                      │
  ├────────────────┼─────────────────────────────────────────────┤
  │ Auth           │ Google OAuth                                │
  └────────────────┴─────────────────────────────────────────────┘

 
  ---
  License                                                                                                                       
                  
  All rights reserved.

  ---
