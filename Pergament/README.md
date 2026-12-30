# Pergament for Amiga

> At 3:17, the typewriter typed my name.

That’s how the Croatian story on this disk begins, translated into English. A few lines later, the narrator’s late father wants to know why someone has left a light on the Moon. Open `Signal-ch1.md` and press **F6** for the ending.

**[Download the complete 0.5.1 BETA](https://github.com/RadoslavD/Amiga/raw/refs/heads/main/Pergament/downloads/Pergament-Amiga-0.5.1-BETA-bundle.zip)** · [Just the application floppy](https://github.com/RadoslavD/Amiga/raw/refs/heads/main/Pergament/downloads/Pergament-Amiga-0.5.1-BETA.adf) · [Keyboard layouts and characters](KEYBOARDS.md)

Pergament for Amiga is a native 68k port of [Pergament](https://pergament.info/), the distraction-free writer for Windows and Android. You get the clack of the keys, a bell at the right margin and a place to keep your notes. Unlike the typewriter in the story, this one waits for you to start typing.

![Pergament on THEA1200 with Croatian and English text, Arabic letters and a minimap on a blue page](images/20261230_223713.jpg)

*Writing on THEA1200. Press **F3** to cycle between this blue theme, [green on black](images/green.png), amber and the regular page.*

## Give it five minutes

1. **Set the memory first.** This beta needs extra RAM on THEA1200. The tested setting is **10 MB total** (2 MB Chip RAM and 8 MB Fast RAM). The minimum is still unknown. Exit Workbench, then choose **Options → Device options → Workbench settings → Memory** from the carousel.
2. **Start Workbench.** Open **Work → System Manager → Media**, mount the application ADF as a data disk, and double-click **Pergament**. On a PC emulator, mount the ADF from Workbench or copy the complete `Pergament` drawer from the ZIP to your Work drive.
3. **Choose your keyboard.** The default adds Croatian letters to the Workbench layout. Press **Ctrl+K**, then **3** for US English, **4** for German or **5** for Romanian. Use the arrow keys to browse all five pages. Press **Enter** for this session or **S** to remember your choice on a writable copy.
4. **Read the story.** Press **Ctrl+O** and open `Signal-ch1.md`. **F6** takes you to the next chapter and **F5** brings you back. Open `Keyboards.md` on the disk to see the multilingual sample.
5. **Write your own first line.** Start a new document with **Ctrl+N** and save it on a writable drive with **Ctrl+S**. Try `Moon-ch1.md` and `Moon-ch2.md` for a pair of linked chapters.

## Make the page yours

| To do this | Press |
| --- | --- |
| Hide the controls and keep just the page | **F1** |
| Switch between light and dark, or cycle the retro colours | **F2** or **F3** |
| Jot down an idea and return to the same sentence | **F4** |
| See the shape of the chapter in the margin | **F7** |
| Silence the keys, or try the bell | **F8** or **Shift+F8** |
| Keep the current line centred and dim the others | **F9** |
| Show line numbers | **F10** |
| Choose a TrueType font or restore the built-in font | **Ctrl+T** or **Ctrl+Shift+T** |
| Check resolution and smoothing, or toggle smoothing | **Ctrl+D** or **Ctrl+Shift+D** |
| See the shortcut guide | **Shift+F1** |

![Pergament 0.5.1 on THEA1200 showing the F1 to F10 commands and keyboard shortcuts](images/20261230_223853.jpg)

*Press **Shift+F1** for this guide. The screenshot shows 0.5.1 before the BETA label was added.*

The main 880 KiB disk includes Pergament Sans and TTEngine. The ZIP adds three optional font disks and the same nine fonts as loose files. Try **Courier Prime** for a typewritten page, **Spectral** for a longer chapter or **Atkinson Hyperlegible** for distinct letter shapes. Keep the selected font available while you write.

## Languages and characters

The menus are in English. The **45 keyboard profiles** include regional variants and your existing Workbench keymap. These are the choices in picker order.

| Page | Layouts, keys 1 to 9 |
| --- | --- |
| 1 | Croatian + Workbench, Workbench, English (US), German, Romanian (Standard), Arabic (101), Croatian (QWERTZ), Polish (Programmers), Russian |
| 2 | English (UK), French (AZERTY), Belgian French, Spanish (Spain), Swiss French / Luxembourg, Italian, Portuguese (Portugal), Irish, Dutch |
| 3 | Swedish / Finnish, Norwegian, Danish, Icelandic, Estonian, Swiss German, Czech, Slovak, Hungarian |
| 4 | Slovenian, Serbian (Latin), Serbian (Cyrillic), Macedonian, Bulgarian (Phonetic), Ukrainian, Greek, Turkish Q, Lithuanian (IBM) |
| 5 | Latvian (QWERTY), Lithuanian, Albanian, Faroese, Maltese (48-key), Belarusian, English (UK Extended, including Welsh accents), Czech (QWERTY), Slovak (QWERTY) |

Try **Čakovec**, **Grüße**, **București**, **Łódź**, **Αθήνα**, **Київ** or **مرحبا**. Use **Ctrl+Shift+K** to swap between two layouts. For a character you rarely need, press **Ctrl+U**, type its Unicode number, and press **Enter**. Try `010D` for **č** or `03A9` for **Ω**.

[Find every layout and its characters](KEYBOARDS.md) · [Browse all 1,796 built-in character mappings](CHARACTERS.md)

## What changes on an Amiga?

Memory and screen space shape this edition. The editor uses a separate chapter and notes buffer, each limited to **32,760 Unicode code points**. Split a longer manuscript into numbered chapters. On indexed displays, smoothing uses four ink levels. A small screen fits fewer lines, while a 1280 × 720 Workbench gives the text more room.

This beta has no range selection, clipboard or export filters. Arabic uses contextual letter forms and basic right-to-left layout. Check mixed-direction passages, punctuation and vowel marks carefully. Font coverage varies. A square indicates a missing glyph and the original character stays in the file.

> [!IMPORTANT]
> **BETA 0.5.1.** File exchange with the Windows and Android editions of Pergament has **not been tested**. We expect ordinary UTF-8 Markdown and plain text to transfer smoothly because the editions use the same basic file formats. Try a copy first and keep a separate backup. The active document can autosave. For the Amiga, use short ASCII filenames ending in `.md` or `.txt` and consistent line endings.

[Read the full Amiga guide](docs/ReadMe.txt) for keyboard shortcuts, backup recovery, file limits and credits. This repository distributes the Amiga binaries and documentation. The ZIP includes the third-party font and library licences. The [SHA-256 checksums](downloads/SHA256SUMS.txt) cover this GitHub bundle and the standalone ADF. The bundle uses different ZIP compression from the original beta archive.

## Where will you write next?

[Visit **pergament.info**](https://pergament.info/) to see the original writing desk and try Pergament on [Windows](https://apps.microsoft.com/detail/9pp66t8bc3t9) or [Android](https://play.google.com/store/apps/details?id=com.pergament.app). Curious about the person who put a typewriter on an Amiga? [Read Radoslav Dejanović’s writing on technology and media at **radoslav.org**](https://radoslav.org/).

If a key produces the wrong letter or a line looks odd, [open an issue](https://github.com/RadoslavD/Amiga/issues). Include your Amiga or emulator, RAM setting, **Ctrl+D** display details, keyboard layout, and a short example of what you expected and what appeared.
