# Marcus for Omarchy — documentation

English | [Español](README.es.md)

> **This repository is documentation only.** It describes the architecture, configuration decisions and lessons of a local voice assistant for [Omarchy](https://omarchy.org) (an Arch Linux desktop). The source code, prompts, persona, voice samples and any credentials are **not** included.

## What it is

Marcus is a voice assistant that runs as a user daemon on an Omarchy desktop. You hold a key, speak, and it:

1. records your voice,
2. transcribes it **locally**,
3. sends the text to a language-model "brain" (Claude),
4. speaks the answer back with a local or edge text-to-speech voice,
5. optionally runs a small, closed catalogue of desktop actions, under a strict safety policy.

It shows its state as a small "orb" in the status bar and can be driven by push-to-talk or an optional wake word.

## Why

- **Voice without a cloud microphone.** Audio capture, voice activity detection, speech-to-text and text-to-speech run on the machine. The brain is the only mandatory network call; cloud voices are optional.
- **Useful, but never reckless.** A voice assistant that can touch the desktop must be boring about irreversible actions. Every action is classified into a risk level before it can run.
- **Built to be reverted.** Installation is a dry run by default, backs up every file it replaces, and has a matching uninstaller.
- **Observable.** Every decision is written to an append-only audit log.

## Architecture

```mermaid
flowchart LR
    subgraph Input
        KEY[Push-to-talk<br/>Hyprland bind]
        WAKE[Wake word<br/>optional, off by default]
        MIC[Microphone capture<br/>ring buffer + VAD]
    end

    subgraph Daemon [marcus-voice daemon]
        STT[STT gateway<br/>Moonshine · Whisper · Parakeet]
        BRAIN[Brain<br/>Claude + tool catalogue]
        POLICY[Policy N0–N3<br/>+ second validation]
        EXEC[Executor<br/>backups, dry-run]
        TTS[TTS<br/>Piper · edge-tts · Kokoro]
        STATE[(status.json<br/>schema v=1)]
        AUDIT[(audit.jsonl<br/>append-only)]
    end

    ORB[Status-bar orb<br/>reads status.json]

    KEY --> MIC
    WAKE --> MIC
    MIC --> STT --> BRAIN --> POLICY
    POLICY -- allowed --> EXEC
    POLICY -- confirm / block --> TTS
    EXEC --> TTS
    BRAIN --> TTS
    Daemon --> AUDIT
    Daemon --> STATE --> ORB
```

The daemon is one Python process with clear seams between stages. Each stage has a fake implementation so the whole pipeline can be tested without a microphone, speakers or network.

## Stack

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![pytest](https://img.shields.io/badge/tests-pytest-0A9EDC?logo=pytest&logoColor=white)
![Omarchy](https://img.shields.io/badge/desktop-Omarchy%20%2F%20Hyprland-1793D1)
![License](https://img.shields.io/badge/docs-AGPL--3.0-blue)

| Area | Options in use | Notes |
|---|---|---|
| Capture and VAD | PipeWire capture, ring buffer, energy VAD + endpointer | Runs on CPU |
| Speech-to-text | Moonshine (default), faster-whisper, whisper.cpp, Parakeet via sherpa-onnx | Chain with fallback and priority rules |
| Wake word | openWakeWord, LiveKit-style detector, STT-verified wake word | Disabled by default |
| Brain | Claude, with a closed tool catalogue | No shell access, no sudo |
| Text-to-speech | Piper (local), edge-tts, Kokoro | Sentence-level streaming and interruption |
| State and audit | `status.json` (schema v1), `audit.jsonl` | Read by the orb and by humans |
| Desktop integration | Hyprland binds, status-bar widget, Omarchy menu entries | Installed by a reversible script |

## Features

- **Push-to-talk** from a Hyprland keybinding. Hold to talk, release to send.
- **Interruption.** A stop key cancels the current turn, including speech in progress.
- **Two audio modes.** `normal` accepts push-to-talk; `game` closes the microphone except for push-to-talk, so a game or a call keeps priority.
- **Status orb.** Shows idle, listening, thinking, speaking and error states from `status.json`.
- **Optional wake word**, switched on and off with its own key binding.
- **Panel toggle** to show or hide the conversation panel.
- **Closed action catalogue.** Only pre-declared actions can run; free-form shell is never offered to the model.

## Safety policy

Every action the brain proposes is classified into one of four levels before it can run.

| Level | Meaning | Behaviour |
|---|---|---|
| **N0** | Read-only (status, time, information) | Runs directly |
| **N1** | Reversible change, for example a window or a setting that can be undone | Runs only after push-to-talk, and the change is backed up first |
| **N2** | Sensitive or hard to undo | Requires a spoken confirmation phrase that is valid for one use |
| **N3** | Irreversible or outside policy (deletion, privilege escalation, data export) | **Blocked.** Never executed, always logged |

Additional rules that shape the design:

- **Catalogue, not shell.** The model selects from named actions with typed arguments. Arguments are validated before the policy sees them.
- **Second validation.** The action is checked again immediately before execution, so a stale confirmation cannot be reused.
- **Backups before writes.** Any file the executor changes is copied first.
- **Dry-run mode.** The installer and the executor can preview what they would change without writing anything.
- **Audit everything.** Allowed, confirmed, blocked and failed decisions all land in the append-only audit log.

## Configuration decisions

These are the constraints the system was designed around. They are documented here because they explain most of the trade-offs.

- **No paid speech API by default.** STT and TTS run locally; cloud voices are optional and selectable.
- **No local text generation.** The model that writes answers is the brain, not a local LLM, to keep GPU memory free.
- **Games come first.** Nothing uses the GPU while a game is running. STT and TTS run on CPU or in the cloud in that case.
- **Secrets stay out of the repository.** API keys come from the environment or from a permission-restricted file outside the project tree. They are never printed or written to logs.
- **Everything is reversible.** The installer writes wrappers and unit files as plain files, backs up what it replaces, and the uninstaller reverses them.

## Testing

- The suite is `pytest`, and tests are deterministic. They do not need a microphone, speakers or network.
- Tests that do need hardware or the network are marked `live` and are skipped by default.
- Each stage has tests against fake backends, plus policy tests (classification, second validation, one-use confirmation, N3 blocking) and executor tests (dry-run, backup, rollback).
- Last recorded run at the MVP close (2026-12-12): **302 passed, 4 skipped** in about 7 seconds, in a Python 3.12 virtual environment built with `uv` from the per-area requirements files.

Run it yourself:

```bash
uv venv .venv
uv pip install -r requirements/core.txt -r requirements/brain.txt -r requirements/stt.txt \
  -r requirements/tts.txt -r requirements/wake.txt -r requirements/ui.txt pytest pytest-asyncio
.venv/bin/pytest
```

## Screenshots

No screenshot is published yet. The status-bar orb is a few pixels tall at the default bar size, so a capture of the full desktop does not show it clearly. A clean capture of the orb in each state is planned.

## Lessons learned

- **Build the seams before the features.** Fake STT, TTS and wake-word backends made most of the pipeline testable before any hardware was involved.
- **Measure before wiring.** A wake-word gate that looked promising in simulation had 0 % recall with real speech models, so it was not integrated. The test that proved it was the reason to keep it out.
- **A status file beats a socket for a status bar.** The orb reads a small versioned JSON file. It is simple to debug and survives daemon restarts.
- **Confirmation must be single-use.** A reusable "yes" becomes a standing permission.
- **Dry-run first, for system changes.** Installing into a live desktop is a diff you read, not a command you trust.

## Status

The MVP was closed on 2026-12-12. The daemon, push-to-talk, STT, brain, TTS, policy levels, audit log and reversible installer are working. The wake word is implemented but disabled, because its real-speech evaluation is still pending. Open questions are tracked in the design notes.

## Origin and configuration on this machine

- Development started on 2026-12-12 as a set of parallel work areas (core, audio, STT, TTS, wake word, brain, UI, deploy), each with its own requirements file.
- The MVP closing report and acceptance checklist are the reference for what is done and what is not.
- Everything in this repository is documentation written by the owner. No upstream code is reproduced. Third-party software is referenced by name and keeps its own license.

## Third-party software

Marcus uses open-source components (Moonshine, Whisper and faster-whisper, Piper, Kokoro, openWakeWord, sherpa-onnx, and others), each under its own license. Their code is not included here. The Claude API is a commercial service under its own terms.

## License

The documentation in this repository is licensed under the [GNU Affero General Public License v3.0](LICENSE). Third-party components keep their own licenses.
