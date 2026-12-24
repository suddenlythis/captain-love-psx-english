# Captain Love (PS1) English translation v1.0

An unofficial fan translation patch for **Captain Love** (Captain Love / キャプテン・ラヴ).
It contains only the changes to the game's files, not the game. You need your own copy of
**Captain Love (Japan)** (SLPM-86216), the Redump version.

Captain Love is a romantic comedy adventure game from Rit's, published by Toshiba-EMI in Japan in 1999 for the PlayStation. A university student in a superhero costume fights his old comrades in Debate Battles, where the weapons are words, to win back the girl he loves. The story runs over nine episodes of illustrated, partly voiced scenes, with a set of four-panel comics to find along the way. This release has the full game in English.

A third-year student at Koizumi University belongs to the Love-Love Party, a campus group that wants love shared out equally among all people. Then he falls for Manami, the only daughter of Professor Nagahori, the Party's General Secretary. When the Professor finds out, he takes his daughter away by force. The student's friend Sugie from the film club has an idea. Put on a costume, become the masked hero Captain Love, and beat the Party's monsters one by one in Debate Battles, the Party's own way of settling arguments. Each episode brings a new opponent, and a new woman who falls for the hero and has to be turned down, if he wants Manami back.

**[Download the patch (v1.0)](https://github.com/suddenlythis/captain-love-psx-english/releases/tag/v1.0)**
 · [How to install](INSTALL.md) · [Checksums](SHA1SUMS.txt)

<p align="center">
  <img src="screenshots/01_title.png" alt="The title screen, with the English credit below the copyright lines.">
</p>

## Progress

Version 1.0: the whole game in English, from the nine episodes and their endings to the Debate Battles, the menus, the pictures with text, the opening logo and the staff roll.

| Area | Status | Details |
|---|---|---|
| English text system | Done | One byte per letter and a proportional English font, placed by the pixel, in the dialogue, the menus and the battles |
| Story | Done | All nine episodes and their endings, the side scenes, the diary and the album |
| Debate Battles | Done | Every battle, with the hero's lines in the text window and subtitles for the opponents' voices |
| Menus and system text | Done | Title menu, scene menu, options, name entry, save and load, memory card messages |
| Pictures with text | Done | The title logo, the menu and screen headings, the 13 four-panel comics, the story pictures and the opening movie logo |
| Staff roll | Done | The ending staff roll redrawn in English |
| Tested on | DuckStation | |

## About the game

| | |
|---|---|
| Released | 11 March 1999, Japan only |
| Genre | Adventure |
| Players | 1 |
| Publisher | Toshiba-EMI |
| Developer | Rit's |
| Platform | PS1 |
| Product code | SLPM-86216 |

It was never released outside Japan.

A third-year student at Koizumi University belongs to the Love-Love Party, a campus group that wants love shared out equally among all people. Then he falls for Manami, the only daughter of Professor Nagahori, the Party's General Secretary. When the Professor finds out, he takes his daughter away by force. The student's friend Sugie from the film club has an idea. Put on a costume, become the masked hero Captain Love, and beat the Party's monsters one by one in Debate Battles, the Party's own way of settling arguments. Each episode brings a new opponent, and a new woman who falls for the hero and has to be turned down, if he wants Manami back.

## Screenshots

| | |
|---|---|
| ![Professor Nagahori, in the first scene.](screenshots/02_first_dialogue.png) | ![Name entry, with up to 8 letters for each name.](screenshots/03_name_entry.png) |
| ![The Party's membership survey.](screenshots/04_survey.png) | ![The meeting in the rain.](screenshots/05_rain.png) |
| ![The menu between scenes.](screenshots/06_scene_menu.png) | ![The options screen.](screenshots/07_options.png) |
| ![Saving a game.](screenshots/08_save.png) | ![Choosing where to go in a free scenario.](screenshots/09_free_scenario.png) |
| ![Sugie of the film club.](screenshots/10_sugie.png) | ![A Debate Battle, with the hero's choices.](screenshots/11_debate_battle.png) |
| ![The opponent's spoken lines have subtitles.](screenshots/12_battle_subtitles.png) | ![The logo in the opening movie.](screenshots/13_opening_logo.png) |
| ![An episode monologue, with its captions.](screenshots/14_monologue.png) | ![A fuzzy choice. Pick an answer and an attitude.](screenshots/15_fuzzy_choice.png) |
| ![The title card of episode 2.](screenshots/16_episode_card.png) |   |

## How to patch

Short version: patch your `Captain Love (Japan).bin` with the `.xdelta` file and open the result
in a PlayStation emulator such as DuckStation, or a console that runs disc images. Put Captain Love (English).cue from the zip next to the patched file and open that cue.

Full instructions, with the checksums to verify your files and the result, are in [INSTALL.md](INSTALL.md).

A save state made on the Japanese game keeps the old program and text in memory, so boot the game fresh after patching. Memory card saves work.

## About this translation

- The game is a deadpan superhero and mock-communist comedy with a sincere love story under it. The English keeps that tone.
- The voices are kept. In the Debate Battles the opponents only speak, so the English version adds subtitles to their lines. The episode monologues, which have no text in the original, are subtitled the same way.
- American spelling. Names are given name first, such as Manami Nagahori. There are no Japanese honorifics.
- The player's name can be up to 8 letters for the surname and 8 for the given name. The default is Toshiba Taro, a joke on the publisher's name.
- The four-panel comics keep their Japanese layout, so the panels and balloons read from right to left.
- Staff names in the credits are written with their usual readings.

## What is in English

- All nine episodes and their endings, the side scenes, the diary and the album.
- Every Debate Battle, with subtitles for the opponents' voices.
- Subtitles for the episode monologues, which have no text in the original.
- Menus, options, name entry, save and load, the memory card messages.
- The title logo, the headings, the 13 four-panel comics, the story pictures.
- The logo in the opening movie.
- The ending staff roll.

## What was changed in the game

English takes more room than Japanese, so besides the words the patch changes how the game draws its
text. Nothing about the story, the events or the rules was changed.

- English is stored one byte per letter and drawn with a proportional font placed by the pixel, so a line holds more than twice as many characters as the original.
- The script and the pictures are larger in English, so the changed archives were moved to the end of the disc. The patched image is a little larger than the original.
- Subtitles are drawn over the opponents' spoken lines in the Debate Battles, on a dark strip at the bottom of the picture.
- The episode monologues get captions in the text window, timed to the voice.
- The name entry screen was laid out again for English letters, 8 for each name.
- The pictures with text listed above were redrawn in English in the style of the original, and the logo in the opening movie was replaced frame by frame.
- The ending staff roll was redrawn in English.
- The title screen has the English credit below the copyright line.

## Not translated

- The voices. The spoken lines stay in Japanese, with the English in the text window or in subtitles.
- Shop signs and other lettering that belongs to the scenery.
- Some sound effects drawn into the comics. A small English version sits beside them.
- The songs.

If you find a problem, please open an issue and say where in the game it happened.

## Version history

| Version | Date | Notes |
|---|---|---|
| v1.0 | 2026-12-24 | First release. The whole game in English, with subtitles for the Debate Battles and the monologues. |

---

This is an unofficial, non-commercial fan work. Captain Love and everything in it belong to their
owners. The patch contains no game data that can be used without an original copy of the game.
