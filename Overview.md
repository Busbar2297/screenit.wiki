# Overview

[العربية](Arabic-overview)

screenIt captures a region, a window or the whole screen, keeps the result editable, and can record that same area to an MP4. It is a Windows desktop application written in Rust: one native executable, using Windows Graphics Capture, Media Foundation and Windows OCR. It does not bundle Electron, a web view, or ffmpeg.

![The screenIt capture bar](https://raw.githubusercontent.com/wiki/Busbar2297/screenit/images/capture-bar.png)

## What you can do from the window

The application is a single window with five views.

| View | What it is for |
|---|---|
| **Capture bar** | The compact launcher. Capture, record, full screen, scrolling, grab text, paste, library, the experimental AI tutorial, settings, and the last capture. |
| **Editor** | Annotate the open image, copy it, export a PNG, or save an editable `.scit` project. |
| **Library** | Everything you have captured, grouped by day, with search. |
| **Settings** | Language, behaviour after a capture, recording quality, and text recognition. |
| **AI tutorial** | An alpha screen. A local model plans a task on the live app, then screenIt records it. Still being tested. See [AI tutorial](AI-tutorial). |

Closing the window does not quit. screenIt stays in the notification area so **Print Screen** keeps working. **Quit** in the tray menu exits. Starting screenIt again while it is already running brings the existing window forward. A second copy does not start.

## A capture, from key press to file

1. Press **Print Screen**, or click **Capture**.
2. Drag a rectangle, or click a window. **Esc** or a right-click cancels.
3. The image opens in the editor (unless you chose silent save).
4. screenIt writes an editable `.scit` file under `Pictures\screenIt` and adds it to the library. That folder follows OneDrive if Pictures is redirected.
5. Mark it up, then **Export PNG**, **Copy**, or **Save**.

**Grab text** does the same kind of selection, then copies the recognised text to the clipboard and stores it in the library. **Record** uses the same selection, counts down from three, and writes an MP4. The floating pause/stop bar is kept out of the video.

## What this version puts in the interface

Version 0.2.14 puts the capture bar, scrolling capture, the editor, recording, the library, settings, text recognition, and the experimental AI tutorial in the window. Image effects, smart redaction, background removal, and video trim/cut/combine are commands on the same engine, reached from `screenit-cli` or the automation channel. They are documented in [Automation](Automation), not as buttons.

## Where to go next

| If you want to… | Read |
|---|---|
| Install the `.msi` or the portable zip | [Installation](Installation) |
| Take a screenshot | [Capturing the screen](Capturing-the-screen) |
| Draw on an image | [Editing and annotation](Editing-and-annotation) |
| Copy text off the screen | [Grabbing text](Grabbing-text) |
| Record video with sound | [Recording](Recording) |
| Have a local model record a tutorial | [AI tutorial](AI-tutorial) |
| Find an older capture | [Library and files](Library-and-files) |
| Change language or OCR | [Settings and languages](Settings-and-languages) |
| Drive screenIt from a script | [Automation](Automation) |
| Look up a key | [Keyboard shortcuts](Keyboard-shortcuts) |

screenIt is an independent project. Snagit is a trademark of TechSmith Corporation. screenIt is not affiliated with or endorsed by TechSmith.
