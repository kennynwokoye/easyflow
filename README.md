<img src="logo.svg" width="96" alt="">

# EazyyFlow

Hold a key, talk, let go. The finished text is at your cursor, in whatever app you are using.

EazyyFlow is a free replacement for Wispr Flow. Speech is recognized on your own computer or phone with [TinyASR](https://github.com/dkaraush/tinyasr) from Telegram. After the languages you choose have been downloaded once, it works without internet, has no account, and never sends what you say anywhere. Up to version 0.2.0 it was called EasyFlow.

**[Download for Windows 10 and 11](https://github.com/kennynwokoye/eazyyflow/releases/latest/download/EazyyFlow-Setup.exe)** · [Install guide](https://github.com/kennynwokoye/eazyyflow/releases/latest/download/How-to-install-EazyyFlow.pdf)

**[Download for Android 8 and newer](https://github.com/kennynwokoye/eazyyflow/releases/download/android-app/EazyyFlow.apk)** · [How it works there](#on-android)

You say

> Um let's meet at two, actually three on Thursday

and it writes

> Let's meet at three on Thursday.

## Using it

1. Start EazyyFlow and choose the languages you speak. English is a 40 MB download, further languages about 30 to 40 MB for each group of related ones.
2. Check that the bars move when you talk. If they do not, choose another microphone from the list.
3. Click into any text field, hold **Right Alt**, talk, and let go.

| To | Do this |
| --- | --- |
| Dictate | Hold the hotkey while you talk |
| Dictate without holding it | Tap the hotkey twice; press it once to finish |
| Throw a dictation away | Press Esc |
| Start or stop without the hotkey | Choose *Start or stop dictating* in the menu of the tray icon |
| Get the last text again | Choose *Copy the last dictation* in the same menu |

The hotkey can be any key such as F9, a single modifier such as Right Alt, or several keys together such as Ctrl+Shift+Space. It can also work as a switch: press to start, press to stop. Hands-free dictation ends by itself after 45 seconds of silence, and any dictation after 10 minutes. If you have moved to another app by then, the text is kept in the history and not written into the wrong window.

The orange key shows how it is going. While you dictate it is held down, and its mouth follows your voice; it looks for the words, is glad when it has learned one, and sorry when something is in the way. When there is nothing to do, it blinks now and then. If animations are turned off in your system, it keeps still.

On keyboards where Right Alt is AltGr, typing characters with it still works: another key pressed right after it cancels the dictation. If you use AltGr a lot, a key such as F9 or Right Ctrl is the calmer choice.

### What gets cleaned up

- Hesitations, repeats and false starts: "um", "the the", "Tuesday, no wait, Thursday"
- Punctuation and capitals, which the recognizer adds by itself
- Spoken commands: "new line", "new paragraph", "comma", "period", "question mark", "open quote" and others
- Lists: "number one … number two …" and "bullet point … bullet point …" become numbered and bulleted lists
- Your own words: names are spelled your way, and a short phrase can stand for a longer text

It works with fixed rules and no language model, so it takes well under a millisecond, gives the same result every time and never invents anything. There are four levels, and the Cleanup page shows live what each one does. English has the full set of rules. Spanish, French, German, Italian, Portuguese, Dutch, Polish, Russian and Ukrainian have fillers and spoken commands. For the other languages the text is written as recognized, with your dictionary applied.

Text is fitted to the app: no capital, full stop or line break in a terminal, no final full stop after a short chat message. This can be turned off.

### Names

A recognizer writes the names it knows and guesses the others. EazyyFlow has three ways to get them right:

- **From the screen.** When you start to dictate, it reads the text around your cursor and listens for the names in it, such as those in the message you are answering. In a test with 32 sentences spoken by two computer voices, 22 names came out right instead of 11, and ordinary sentences did not change.
- **From your corrections.** Fix a misheard name in the text, and EazyyFlow adds it to your dictionary and says so. It watches for a minute after a dictation, and longer while you keep editing, in apps that let other programs read the text field. *Fix a word* on the Home page does the same for every dictation in the history. Only names and terms are learned, and only if they sound like what was written.
- **From you.** Add a word on the Dictionary page. What was learned is there as well, and can be changed or deleted.

Names are found by their capital letter, so the first way does not help in languages without them.

### Recordings

Drop a voice message, a lecture or a video into the window, and its text appears on the Recordings page. It reads MP3, M4A, AAC, WAV, FLAC, OGG, Opus, AIFF, CAF, MP4, MOV, MKV and WebM. On a laptop, ten minutes of speech took half a minute. Hesitations are left out and the text gets paragraphs; what was said is not changed otherwise. While you dictate, the recording waits.

## On Android

The key floats over the keyboard in every app. Hold it while you talk, or tap it to talk without holding. The history, the dictionary, snippets, cleanup and languages are as on Windows, and a voice message can be shared with EazyyFlow to get its text.

The Android app also gets used to your words:

- **Names you correct** are remembered from then on.
- **Names you say often** are picked up when they are in no English dictionary and you have said them in three dictations on two days. They show as *Picked up* on the Dictionary page.
- **Changes you keep making** by hand are offered: after three times, EazyyFlow asks whether to make them for you.

This is counted on the phone, next to the history, and is gone when you delete the history. It is about words, not about your voice or your accent.

**To install it**, open the downloaded file and let your browser or file app install it when Android asks. The app then shows what else it needs. On Samsung phones, *Auto Blocker* in the settings may have to be turned off for the installation. New versions are downloaded by themselves, and EazyyFlow asks before it installs one.

## Privacy

- Sound is only ever in memory. It is never written to disk or sent.
- To catch the first word, the microphone stays open and the last 0.4 seconds are kept in memory. Turn off *Keep it ready* to open it only while you dictate. Bluetooth headsets are always opened only while you dictate, because an open microphone lowers their sound quality.
- To find names, EazyyFlow reads the title and the visible text of the window you dictate into, once, when you start. To learn from corrections, it reads the text field it has just written into, for at most five minutes and only while that field has the focus. The text stays in memory, is not logged, and is dropped right after; only a corrected word is kept, in your dictionary. Password fields are never read. Both can be turned off on the Dictionary page.
- The texts of recordings are gone when EazyyFlow quits, unless you save them.
- The history is one plain file on your computer. It can be turned off, limited to some days, or deleted.
- The log never contains what you said.
- EazyyFlow connects to two places. Hugging Face, for the languages you ask for: every file is checked against a checksum that is part of the program. And GitHub, a minute after the start and then once a day, to ask for a new version of EazyyFlow. That request contains nothing about you or your dictations, but as with every website, GitHub sees your IP address. Turn off *Get new versions* on the General page, and it is never made.
- The windows themselves are not allowed to use the network. On Windows that includes the system's web view, which would otherwise look for updates of its own at Microsoft; with this version no connection was seen in five and a half minutes of use.

## Install

**Windows 10 and 11**: download [EazyyFlow-Setup.exe](https://github.com/kennynwokoye/eazyyflow/releases/latest/download/EazyyFlow-Setup.exe) and open it. It is not signed with a paid certificate, so Windows may warn about it: choose *More info*, then *Run anyway*. On some Windows 11 computers Smart App Control blocks every program without such a signature.

### New versions

EazyyFlow looks for a new version by itself and downloads it in the background. Then *Restart to update* appears in the window and in the menu of the tray icon. The restart takes about 15 seconds, and settings, languages and history stay. *Look now* on the General page asks at once.

If you have EasyFlow, this version takes its place, as an update or installed by hand over it: the old program, its shortcuts and its entry in the installed apps go away. Settings, history, dictionary and languages stay, and so does starting with Windows. The folder with them is still called `dev.easyflow.dictation`.

A new version is only installed if it is signed with the key of EazyyFlow. The public half of that key is part of the program, so a file that was changed on the way or put in place by somebody else is refused, and so is an old version under a new number.

### Permissions

Windows needs none, except that *Settings, Privacy & security, Microphone, Let desktop apps access your microphone* must be on. Apps that run as administrator take no input from ordinary programs. When one has the focus, EazyyFlow leaves the text on the clipboard and says so.

## Languages

89 languages are listed on the Languages page. Choose the ones you speak, in order of use; EazyyFlow notices after about a second of speech which one it is.

## Licenses

EazyyFlow is built with work by others, among it TinyASR (Apache License 2.0), Silero VAD (MIT), Symphonia (MPL-2.0) and the fonts IBM Plex Sans and Newsreader (SIL Open Font License). The full list with all licenses comes with the app. Not affiliated with Wispr or Telegram.
