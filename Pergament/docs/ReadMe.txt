PERGAMENT FOR AMIGA 0.5.1 BETA
Anthropos metron d.o.o.  |  30 December 2026  |  https://pergament.info/

BEFORE YOU WRITE

This is a BETA release. Interoperability with Pergament for Windows
PCs and Android has not been tested. Work on copies when moving files
between editions. Keep a separate backup of your original drafts.
The Amiga edition saves UTF-8 text and can autosave an open file.

EXTRA RAM REQUIRED

This beta needs more RAM than the default THEA1200 configuration.
Tested on THEA1200 with 8 MiB Fast RAM. The minimum is unconfirmed.

Save your work and exit Workbench. From the carousel, go to
Options > Device options > Workbench settings. Set Memory to
10 MB total (2 MB Chip RAM and 8 MB Fast RAM), then start Workbench.
On other emulators, configure 2 MiB Chip RAM and 8 MiB Fast RAM.
If memory is low, Pergament may fail to start or open notes.

PERGAMENT FOR WINDOWS PC AND ANDROID

Pergament gives you a quiet place to write, with optional typewriter
sounds. On Windows and Android you can keep your chapters as plain
text or Markdown files in a folder you choose.

Product information and downloads
https://pergament.info/

Windows PC (Microsoft Store)
https://apps.microsoft.com/detail/9pp66t8bc3t9

Android (Google Play)
https://play.google.com/store/apps/details?id=com.pergament.app

GETTING STARTED

Mount the ADF from Workbench. Double-click Pergament. To install on
Work, copy the complete drawer from the ZIP, or copy all the files
from the ADF. Use Window > Show > All Files to see the library and
font. Keep the executable, icon, ttengine.library, PergamentSans.ttf
and licence notices together. In Shell use Stack 32768.
Save documents to a writable Work drawer. This disk is nearly full.

On THEA1200 keep the primary FAT32 Workbench stick inserted. Select
Options > Switch to Workbench mode. Open Work > System Manager > Media
and insert the ADF in a free floppy drive. This is a data disk.
Eject a secondary USB stick via System Manager before removal.
See https://retrogames.biz/support/thea1200/workbench/

DISPLAY AND FONTS

Ctrl+D shows resolution, font, keyboard, sound and smoothing (AA).
To change resolution, quit, open Prefs > ScreenMode in Workbench and
try a supported UAE graphics mode. Try Use before saving. Relaunch.
The body text uses 12 px for small displays, 19 px from 640 x 480
and 26 px from 1600 x 900. Try 1280 x 720 or 1920 x 1080.

Boot Workbench normally. No manual SetPatch command, system edits or
font installation are required. The disk includes TTEngine 7.2 and
Pergament Sans, a proportional TrueType font. On a 68020 or newer,
Pergament tries to load it at startup. Ctrl+D reports TrueType Sans.
The font covers ASCII and selected European letters. Other
characters use the built-in proportional font where available.

If TrueType is unavailable, Pergament starts with its built-in font.
Ctrl+D reports Built-in. Croatian input works with either font.

Ctrl+T selects a TrueType font. Ctrl+Shift+T restores the built-in
font. For additional fonts open Fonts from the ZIP or insert one of
the following disks in DF1: and select a .ttf file with Ctrl+T.

Pergament-Classic.adf   DejaVu Serif, DejaVu Sans Mono, Courier Prime
Pergament-Sans.adf      DejaVu Sans, Atkinson Hyperlegible
Pergament-Writing.adf   OpenDyslexic 3, IBM Plex Mono, Crimson Text,
                        Spectral

Keep the selected font available. All include Croatian characters.
Coverage of other languages varies. Try full DejaVu Sans for Greek
or Cyrillic. Arabic uses the built-in glyphs.

Ctrl+Shift+D switches antialiasing on or off for this session.
It starts on. Ctrl+D shows the active rendering mode.
  AA 4         Four ink levels on indexed screens, plus the paper.
  AA native    TTEngine smoothing requested on high-colour screens.
  AA bitmap    Built-in font with softer edges.
  AA fallback  Insufficient colours or cache memory. TTEngine draws.
  AA off       Solid text. Small controls retain soft edges.
On indexed displays, large glyphs can use TTEngine directly. If
typing feels slow, try Ctrl+Shift+D to use simpler rendering.

Font choices last for the current session. Rendering is per character
without kerning. Large faces may overlap. Headings and controls keep
their built-in glyphs.

KEYS

F1    Show or hide the top strip. The counts cover logical lines,
      words and characters. Click Save, Open or Help on wide screens.
F2    Light or dark page.
F3    Cycle green on black, amber on black, yellow on blue and normal.
      PC text/background RGB pairs are 00EE00/000000, FFAA00/000000
      and FFFF00/0000AA.
F4    Switch between your chapter and an independent notes buffer.
      Save the notes with Ctrl+S or open a notes file with Ctrl+O.
      F4 again returns to the chapter. Both buffers retain edits.
F5    Previous numbered chapter in the same drawer.
F6    Next numbered chapter in the same drawer.
F7    Show or hide a page overview on the right. Spaces, tabs and
      empty lines leave gaps. Long lines continue on the next map row.
F8    Toggle the typewriter. Audio starts on. Shift+F8 enables sound
      and tests the bell. Wait for it to finish before typing.
      Keys, Space and Return have different samples. A new strike
      interrupts the previous sound on the single audio channel.
      If a channel is unavailable, close other audio players and retry
      Shift+F8. Ctrl+D reports channel availability, not host volume.
F9    Keep the current row centred and dim the other rows.
F10   Toggle numbers for the wrapped rows on screen.

Help or Shift+F1 shows the key guide. Click the page to position the
caret. Use the arrow keys to move. Shift+Left and Shift+Right jump
to the start and end. Ctrl+Z toggles the last editing group.

Ctrl+S saves. Ctrl+Shift+S saves to a new name. Ctrl+O opens a file.
Ctrl+N starts a blank document after saving. Ctrl+Q quits from the
chapter view or returns from saved notes. Ctrl+Shift+Q twice discards
unsaved changes in the active buffer. In notes it returns to the page.
Save both buffers before leaving Workbench.

SAMPLE DOCUMENTS

Press Ctrl+O and open Keyboards.md from the Pergament drawer or main
disk to see accented Latin letters, Greek, Cyrillic and Arabic.
For a short story in Croatian, open Signal-ch1.md and press F6 to
read Signal-ch2.md. Press F5 to return to the first chapter.

FILES AND UNICODE

Use Book-ch1.md, Book-ch2.md and so on. Chapter navigation looks for
the adjacent number without leading zeros. Save before switching.
Use ASCII filenames of at most 30 characters ending in .md or .txt.
The opening '# ' of a level-one heading is hidden while editing
another row on the larger display. Other Markdown stays visible.

New text files are UTF-8 by default. Existing UTF-8 BOMs and consistent
LF or CRLF endings are preserved. No conversion to a local code page
is required. Invalid UTF-8, mixed newlines and unexpected ASCII control
bytes are refused. Tabs appear as spaces. Limit per buffer is 32760
Unicode code points. A combined accent can count as a separate position.

KEYBOARD LAYOUTS

Ctrl+K opens the picker at the active layout. Left and Right change
pages. Press 1 to 9 on the number row for the current page, click
a row, or move with Up and Down and press Enter. Esc cancels.
Ctrl+Shift+K switches between the last two layouts. Ctrl+D reports
the active layout. Chapters and notes share the same keyboard.
Changing layouts never converts existing text.

PAGE 1   Original layouts

1  HR     Croatian + Workbench
2  WB     Workbench
3  US     English (US)
4  DE     German
5  RO     Romanian (Standard)
6  AR     Arabic (101)
7  HR-Z   Croatian (QWERTZ)
8  PL     Polish (Programmers)
9  RU     Russian

PAGE 2   Western Europe

1  UK     English (UK)
2  FR     French (AZERTY)
3  BE     Belgian French
4  ES     Spanish (Spain)
5  CH-F   Swiss French / Luxembourg
6  IT     Italian
7  PT     Portuguese (Portugal)
8  IE     Irish
9  NL     Dutch

PAGE 3   Nordic and Central Europe

1  SE/FI  Swedish / Finnish
2  NO     Norwegian
3  DK     Danish
4  IS     Icelandic
5  EE     Estonian
6  CH     Swiss German
7  CZ     Czech
8  SK     Slovak
9  HU     Hungarian

PAGE 4   Southern and Eastern Europe

1  SI     Slovenian
2  SR-L   Serbian (Latin)
3  SR-C   Serbian (Cyrillic)
4  MK     Macedonian
5  BG     Bulgarian (Phonetic)
6  UA     Ukrainian
7  EL     Greek
8  TR     Turkish Q
9  LT     Lithuanian (IBM)

PAGE 5   More European layouts

1  LV     Latvian (QWERTY)
2  LT-S   Lithuanian
3  AL     Albanian
4  FO     Faroese
5  MT     Maltese (48-key)
6  BY     Belarusian
7  UK-X   English (UK Extended)
8  CZ-Q   Czech (QWERTY)
9  SK-Q   Slovak (QWERTY)

To remember a layout, highlight it with the arrows and press S in
the picker. This also activates it. Only this action writes the small
Pergament.keys file beside the application. Use a writable copy on
Work to save a default. On read-only media use Enter or a number for
the current session. No Workbench keyboard files are changed.

The built-in layouts use physical Amiga key positions. Use either Alt
for the third layer. Shift+Alt selects its uppercase variants. On DE,
Alt+Q types @ and Alt+E types the euro sign. For a dead accent, type
the next letter to combine or Space for the accent itself. Caps Lock
changes letters only. Ctrl shortcuts use US positions on Greek, Arabic
and Cyrillic layouts. Ctrl+Z follows Z on QWERTZ. Ctrl+Q and Ctrl+Z
follow Q and Z on AZERTY. The picker uses physical positions for its
numeric shortcuts, even if the top row normally types accents.
Layouts follow common PC conventions adapted to the Amiga keyboard.
Some extra ISO keys, Alt combinations and dead keys may differ.
AmigaDOS filenames and system dialogs still use the Workbench map.

On HR, [ gives s-caron, ] gives d-stroke, ; gives c-caron, ' gives
c-acute and backslash or the extra key next to Return gives z-caron.
Alt restores punctuation on those keys. The system controls Y and Z.
On RO the same keys give A-breve, I-circumflex, S-comma, T-comma and
A-circumflex. Alt restores the bracket and punctuation keys.

AR uses built-in glyphs for Arabic. B inserts lam and alef as two
letters in the document. The display joins common letter forms and
shows Arabic-led rows from the right, with digits in reading order.
Arrow movement follows the row direction. Mixed text uses simple runs.
Punctuation, parentheses, multiple vowel marks, embedded phrases and
wrapped mixed-language paragraphs can differ from full Unicode bidi
and shaping. Check these before publication.

For quick Croatian input, press Ctrl+G before each letter, then c for c-caron,
x for c-acute, d for d-stroke, s or z for a caron. Use capitals for
uppercase. Ctrl+U accepts hexadecimal Unicode and Enter inserts it.
Try 010D for c-caron or 03A9 for capital omega. Esc cancels.

The built-in font covers most Latin, Greek and Cyrillic letters,
Arabic keyboard characters and selected symbols. A square indicates a
missing glyph. Its original code point stays in the file. Editing works
one code point at a time. Emoji rendering is unavailable.

RECOVERY

An asterisk in the F1 strip indicates unsaved changes. Until the first
save each buffer exists only in memory. An edited, named buffer saves
after approximately 300 active ticks, around 30 seconds. Only the
visible buffer autosaves. A failed save pauses the timer. Retry with
Ctrl+S or use a new name with Ctrl+Shift+S.

Each replacement keeps the old file in a neighbouring PG drawer,
such as PG00002/Book-ch1.md. These backups accumulate. Watch free
space and archive old copies. The number is not a timestamp.

A replacement uses two renames. A reset between them can leave the
chapter path empty. Preserve all PG drawers. Look for the original
filename and a file called Pending inside. Copy each to a DIFFERENT
new .md or .txt name and inspect both. Pending can be incomplete.
Keep an independent backup off the Work disk image. File permissions,
links and comments do not transfer to a replacement.

REQUIREMENTS AND LIMITS

Target 1280 x 720. Minimum 528 x 192 with four colours. On displays
with 16 colours or fewer, Pergament tries to open its own 16-colour
screen in the same mode. This preserves the Workbench palette. If
memory or the display mode prevents that, Workbench supplies the
nearest available colours. AGA or RTG is best for exact colours.
The program needs about 710 KiB of free contiguous Chip RAM plus
936,000 bytes for the document workspace. Smoothing can use another
33 KiB of Chip RAM. Notes need an additional 396,000 bytes. Workbench,
fonts and windows also use memory.
This build has no range selection, clipboard or export filters.

CREDITS AND LICENCES

The bitmap strikes derive from DejaVu Sans. Pergament Sans is a
renamed, unhinted subset of DejaVu Sans. See Font-Licence.txt.
TTEngine 7.2 copyright (c) 2002-2005 Grzegorz Kraszewski.
This software is based in part on the work of the FreeType Team.
Portions copyright (c) 1996-2002 The FreeType Project.
https://www.freetype.org/   See TTEngine-Licence.txt for full terms.

Typewriter key, space, return and bell recordings adapted from the
Pergament desktop edition. Sound credits include Joseph Sardin
(BigSoundBank) and contributors on Freesound.
