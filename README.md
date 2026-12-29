<div align="center">

# T9 Code

**A phone-first fork of [T3 Code](https://github.com/pingdotgg/t3code).**

Dictate to your agents instead of typing, annotate their answers, listen to replies with text-to-speech and follow work through inline progress cards. The Mac and Linux desktop apps follow upstream’s nightly builds.

**[Download for Mac or Linux x64](https://github.com/jonpage0/t3code-releases/releases)**&emsp;[See what's different](#at-a-glance)

<img src=".github/readme/phone-swipe-send.png" width="240" alt="A thread washed green from the right edge, with a green send-arrow disc under the Git button: letting go of this swipe sends the reply">&nbsp;&nbsp;<img src=".github/readme/phone-note-inline.png" width="240" alt="A note being written on the word 'sum' in an assistant reply, with Remove and Save, and a pill counting one pending note above the composer">

<sub>Pull far enough and the cue turns green to send. A note pinned to one word of an answer.</sub>

</div>

## At a glance

| Feature                                           | What it does                                             | Where                    |
| ------------------------------------------------- | -------------------------------------------------------- | ------------------------ |
| [Swipe to dictate](#swipe-to-dictate)             | Swipe left to dictate, pull until it's green to send     | iPhone                   |
| [Enhanced annotations](#enhanced-annotations)     | Pin comments to passages and send them with a reply      | Everywhere               |
| [TTS responses](#tts-responses)                   | Hear replies with ElevenLabs and custom rewrite guidance | Everywhere               |
| [Model controls](#model-controls)                 | Compact model badges, effort controls and cycle keys     | iPhone, Mac              |
| [Finding threads](#finding-threads)               | Group by status or project, open details from a title    | iPhone                   |
| [Follow-along cards](#follow-along-cards)         | Read named steps, status and results inline              | Everywhere               |
| [Extra folders](#extra-folders)                   | Find files from additional folders in composer search    | Everywhere               |
| [Provider fixes](#server-and-providers)           | Codex tiers with managed sign-in, Opus at Extra High     | Server                   |
| [Saved roles](#saved-roles)                       | Save instructions and assign work from a message or note | Everywhere               |
| [DeepCut](#deepcut)                               | Search selected sources and save replies                 | Mac or Linux host        |
| [Discord investigations](#discord-investigations) | Ask about a project from a bound Discord channel         | Linux x64 host           |
| [Standalone server](#standalone-server)           | Run the CLI and web client without the desktop app       | Apple Silicon, Linux x64 |
| [Desktop nightly builds](#how-builds-are-made)    | Apple Silicon DMG and Linux x64 AppImage                 | Mac, Linux               |

## On iPhone

Run a session with the keyboard down: dictate, annotate, listen, and follow its progress.

### Swipe to dictate

Swipe left across a thread to start dictating into the draft, and swipe again to stop. A disc under the Git button shows what letting go will do: blue starts dictation, red stops one that's recording, and green sends. Pull until it turns green, marked by a firm tap, and letting go sends the message as soon as the transcript is ready. Ease back and it only dictates.

<p align="center">
  <img src=".github/readme/phone-swipe-dictate-light.png" width="240" alt="A thread in light mode washed blue from the right edge, with a blue microphone disc under the Git button: a short swipe left starts dictation">
</p>

- Turn swipe dictation on in **Settings → Swipe actions**. Configure its transcription method in **Settings → Voice**.
- **Pull to send** sets how far that is: Short, Medium (the default), Long, or Off for a swipe that only dictates.
- While you're writing a note, the swipe dictates into the note. The message box shows its recording bar, labelled **Dictating into note**, and the cursor waits after the new text.
- Dictation follows upstream: Apple on the phone, a paired environment, or cloud.
- Code blocks and tables that can still scroll keep scrolling, so a swipe across them doesn't start dictation.

### Enhanced annotations

Select a passage in a reply and choose **Annotate**. Your comment is pinned to that passage, and your notes go out with the next message, quotes included.

<p align="center">
  <img src=".github/readme/phone-annotate-menu-light.png" width="240" alt="The iOS selection menu over a reply, offering Annotate, Copy and Copy as Markdown">&nbsp;&nbsp;<img src=".github/readme/phone-notes-review.png" width="240" alt="The Pending notes sheet showing a quoted passage with its comment and Show passage, Edit and Remove actions">
</p>

- Tap a highlighted passage to reopen its note.
- Review pending notes before sending, edit or remove them, or return to their passages.
- Notes can go out on their own, without a message. The reply itself is never changed.

### TTS responses

Use Play beneath a completed reply to hear it with ElevenLabs. **Settings → TTS** groups the key, voice, synthesis model, speed, and optional rewrite for listening on Mac/web and iPhone.

- Pick a voice from your ElevenLabs account, preview it, and choose a speed from 0.7× to 1.2×.
- **Rewrite for listening** turns formatting, code, tables and long paths into spoken prose. Choose its model and add **Custom instructions**, such as preferred pronunciation. Blank instructions preserve the defaults; **Use defaults** clears them.
- Speech runs on one connected environment, identified on the settings page. Its API key stays on that server.
- iPhone queues narration for lock-screen/background playback. Play/pause and Stop shortcuts control narration you already started; playback never automatically starts another response.
- On iPhone, when no server has an ElevenLabs key, Read aloud can hand the text to ElevenReader instead.

### Follow-along cards

An agent using the follow-along format can put a named run, its steps, what it is doing, and what it needs from you in a `run-card` block. T9 renders that block as an inline card on web and iPhone. Cards support streaming, thread find, copying, and spoken playback. Unrecognized or invalid blocks remain ordinary code.

### Model controls

Tap the model badge in the composer to choose a model and adjust the effort and speed options it supports.

<p align="center">
  <img src=".github/readme/phone-model-picker.png" width="240" alt="The model sheet listing Codex and Claude models, with filter, permissions, effort, speed and favorites controls pinned beneath the list">
</p>

- Effort reads as four rising bars, then one flame for Max and two for Ultra. A bolt appears only for Fast or Ultrafast.
- A thin ring around the send button shows how full the context window is.

### Finding threads

Group the thread list by status or by project. Fold the projects you're not working in and drag the rest into your own order. Thread headers and the inspector follow upstream.

<p align="center">
  <img src=".github/readme/phone-thread-list.png" width="240" alt="The thread list grouped by project, with one project folded and two expanded to show their threads">
</p>

- The environment, project and grouping filters stay hidden until you pull down past the top.
- On a hardware keyboard, <kbd>Cmd</kbd>+<kbd>Shift</kbd>+<kbd>[</kbd> and <kbd>]</kbd> switch sessions, and <kbd>Ctrl</kbd>+<kbd>Tab</kbd> returns to the last one.

## Saved roles

To investigate a failed test, open **Settings → Roles** and choose the machine running the project. Start from the **Hunter** template. Leave **Use parent model** on to follow the current conversation, or turn it off to choose the account, model and available effort and speed settings. Save the role.

Select the error in a reply and add a note. Type `@hu`, choose **Hunter** from the menu and ask “What caused this failure?” Check the assignment in your draft, then send it. Hunter gets the passage and your note. You can open the report when the task finishes. Typing a name without selecting it leaves it as ordinary text.

## DeepCut

Install DeepCut separately on the Mac or Linux machine hosting your threads. Open **Settings → DeepCut** on desktop or web, select that machine and verify the installation. Choose which sources to share and use **Connect agents** if needed. New agent sessions can search those sources.

**Share all sources with agents** includes future sources. Turning it off keeps current sources shared. To stop sharing a particular source, turn it off individually.

To keep an answer, open it in the reader and choose **Save to DeepCut**. The host needs an active DeepCut connection and a single history source that indexes that thread. Open **Saved to DeepCut** to copy the bookmark handle or remove the bookmark.

## On Mac and the web

Faster ways to answer an agent from the keyboard.

### Enhanced annotations

Select text in a reply and start typing to annotate it. **Agree** and **Disagree** add the quote with an editable comment. Review it in the draft before you send.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/desktop-annotate-toolbar-dark.png">
  <img src=".github/readme/desktop-annotate-toolbar-light.png" width="820" alt="A reply with a bright yellow draft quote, a lighter sent quote, and the selection toolbar offering Annotate, Agree and Disagree">
</picture>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/readme/desktop-annotation-dark.png">
    <img src=".github/readme/desktop-annotation-light.png" width="320" alt="A popover listing two sent annotations, each with its comment above the quoted passage">
  </picture>
</p>

- <kbd>Enter</kbd> saves a note; <kbd>Cmd</kbd>/<kbd>Ctrl</kbd>+<kbd>Enter</kbd> saves it and sends the message. Drag the editor by its grab bar to move it out of the way.
- Draft quotes have a solid gold underline. Sent quotes have a dotted blue underline. Click one to read what you wrote.
- The thread details card lists your current drafts and, folded beneath them, everything already sent.
- Rebind Annotate, Agree and Disagree in **Settings → Keybindings**.

### Extra folders

Add up to eight folders in **Settings → Projects → a project → Extra folders** on Mac or web. Their files then appear in the composer’s `@` search on Mac, web and iPhone, including threads running in worktrees.

This expands file search and mentions. Changed files, diffs and rewind still apply to the thread’s workspace.

### Keyboard

| Keys                                                           | Does                   |
| -------------------------------------------------------------- | ---------------------- |
| <kbd>Cmd</kbd>+<kbd>Option</kbd>+<kbd>M</kbd>                  | Next favorite model    |
| <kbd>Cmd</kbd>+<kbd>Option</kbd>+<kbd>S</kbd>                  | Next speed tier        |
| <kbd>Cmd</kbd>+<kbd>Option</kbd>+<kbd>E</kbd>                  | Raise reasoning effort |
| <kbd>Cmd</kbd>+<kbd>Option</kbd>+<kbd>P</kbd>                  | Pause or resume speech |
| <kbd>Cmd</kbd>+<kbd>Option</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd> | Stop speech            |

Off the Mac, read <kbd>Cmd</kbd> as <kbd>Ctrl</kbd>. Holding a combination doesn't repeat it. Change these shortcuts in **Settings → Keybindings**.

## Discord investigations

Discord runs on **Linux x64** in both the desktop app and the standalone server. Open **Settings → Discord** in the Linux app or the web client served by that machine. Set up the bot, then use `/t3 bind` in Discord to choose a project.

Under **Bound channels**, turn on **Member investigations** to let channel members ask about the project. **Watcher investigations** lets the bot start a supervised investigation when a conversation needs project data. Both start off. Shadow mode lets you review what the watcher would investigate.

## Server and providers

Changes on the server, so every client gets them.

- **Codex speed tiers with T3-managed ChatGPT sign-in.** The picker shows the tiers your account offers, such as Fast, and uses the chosen one for turns and text generation.
- **Opus 5.5 starts at Extra High effort** unless you choose another level.
- **Quotes survive a provider switch.** Quoted passages and their comments carry over in full when a thread changes provider.
- **Remote servers.** T9’s SSH launcher uses the fork on Apple Silicon Macs and Linux x64. Other supported platforms use the matching upstream nightly.

## Install and update

### Mac

1. Download the newest **arm64 `.dmg`** from [Releases](https://github.com/jonpage0/t3code-releases/releases). Builds are for Apple Silicon, signed and notarized.
2. Drag the app to Applications. It installs as **T3 Code (Nightly)**.
3. Connect your providers as you would in T3 Code. Use **Check for Updates** to download new builds from the fork. Wait for active tasks to finish before choosing **Restart**.

A fork version is the upstream build number × 1000 + n, so `0.1.7-nightly.20261102.4080002` is the second fork build on upstream nightly 4080. Native passkeys are off in these builds; browser sign-in works.

### Linux x64

Download the **AppImage** from the Linux x64 link in the [release notes](https://github.com/jonpage0/t3code-releases/releases). Make the file executable with `chmod +x`, then open it. The desktop app uses the fork’s nightly update feed.

### Standalone server

In the [nightly release notes](https://github.com/jonpage0/t3code-releases/releases), find **Headless / SSH server**. Choose **macOS arm64** for an Apple Silicon Mac or **Linux x64** for a Linux machine with an x86-64 processor. Extract the archive and keep its files together. From the extracted folder, run `./t3 serve /path/to/project` with your project’s path. Leave the terminal open and use the pairing details it prints.

### iPhone

The iPhone app is available by invitation through TestFlight. Install new builds there for native changes. Compatible updates can arrive over the air between builds.

- **Settings → About → Version** shows which update is running.
- Pair it with a T9 desktop app or standalone server. Update the host as well as the phone to use new features such as saved roles.

## How builds are made

Releases are cut by hand when upstream publishes a new nightly. The nightly is merged into the fork, the fork's checks and its own tests run against it, the Mac app is signed and notarized, and the Linux x64 AppImage passes a desktop launch test. Both desktop downloads and both CLI archives are published here. A failed check stops the release before anything is published.

- Release notes keep upstream's highlights and fixes, and link back to this page.
- This repository holds desktop installers, CLI and server archives for Apple Silicon and Linux x64, update metadata and checksums. The fork's source and the iPhone builds are maintained privately.

## Credit and license

T9 Code is built on [T3 Code](https://github.com/pingdotgg/t3code) by T3 Tools Inc., and nearly all of it is their work. This is an unofficial personal fork, not affiliated with or supported by T3 Tools. For upstream's install guide and documentation, see the [T3 Code repository](https://github.com/pingdotgg/t3code).

T3 Code is MIT-licensed. Its license is in [LICENSE](LICENSE), and the app includes its license and dependency notices.
