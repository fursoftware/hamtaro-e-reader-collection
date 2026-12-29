# Hamtaro e-Reader Collection

A Game Boy Advance ROM hack that puts 46 Japanese Hamtaro e-Reader card programs on one cartridge, translated into English, with no e-Reader or cards needed.
It starts straight in a menu, sorted by type, with a preview picture for every entry.

| Main menu | Minigames | Hamtaro's Wheel Spin |
|:---:|:---:|:---:|
| ![Main menu](images/01-menu.png) | ![Minigames list](images/02-minigames.png) | ![Hamtaro's Wheel Spin](images/03-wheel-spin.png) |
| **Profile Cards** | **Ham-Chat word list** | **Fortune-Telling** |
| ![Sandy's profile](images/04-profile.png) | ![Ham-Chat word list](images/05-ham-chat.png) | ![Laura's fortune-telling](images/06-fortune.png) |
| **Mini-Hams Adventure** | **Mole battle** | **Catch the Star Candy!** |
| ![Niiham in the adventure](images/07-adventure.png) | ![Flower Mole Gang battle](images/08-mole-battle.png) | ![Catch the Star Candy!](images/09-star-candy.png) |

## What is inside

| Category | Entries |
|---|---|
| Minigames | 7 |
| Profile Cards, each with a quiz | 6 |
| Ham-Chat Quizzes, 86 words in all | 12 |
| Fortune-Telling, with six fortunes | 1 |
| Mini-Hams Adventure: story, battles and concert | 20 |

## How to play

You need your own copy of the Japanese e-Reader+ ROM, **Card e-Reader+ (Japan)**. No ROM is included here, so please don't ask for one.

| | Original Card e-Reader+ (Japan) | Patched |
|---|---|---|
| Size | 8,388,608 bytes | 8,388,608 bytes |
| CRC32 | `4139E7C3` | `88867900` |
| SHA-1 | `2af41785dd72c664e8a1c0f1e1ce0edcd105dd5e` | `c3fa76f1907900a5615eeace576d25888d15c739` |

1. Download [the `.bps` patch](patch/hamtaro-e-reader-collection-v2.0.bps).
2. Open a BPS patcher, such as [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/) in your browser or Floating IPS.
3. Choose your Card e-Reader+ (Japan) ROM and the patch, then apply it.
4. Play the new ROM in a GBA emulator, or on a flashcart (not tested).

With Python 3 you can use the included script instead:

    python3 apply_bps.py "Card e-Reader+ (Japan).gba" patch/hamtaro-e-reader-collection-v2.0.bps "Hamtaro e-Reader Collection.gba"

## Controls and tips

- **A** opens, **B** goes back, **L/R** jump to the first or last entry.
- To leave a program, press **START**, then **B** at the "END" screen.
- **Adventure:** start with Goham. At "Now choose the next card", open the character or gang that was just mentioned. The other cards are empty until the story reaches them.
- **Profiles:** pages showing "?????" fill in after you pass that hamster's quiz.
- **Ham-Chat:** passing a quiz opens its word list.
- **Fortunes:** each one opens after you pass two particular quizzes. The boxes under it show how many you have passed.
- Progress is saved.

## Known issues

- Tested in an mGBA-based emulator only, not on real hardware.
- Two small speech graphics, in Howdy's and Oxnard's games, are still in Japanese.

## Translation

- All 86 Ham-Chat words are the official ones from the English *Hamtaro: Ham-Ham Heartbreak*, matched with the help of [this word list](http://hamtarogamewalkthrough.blogspot.com/2009/04/ham-chats.html) and [this forum list](https://fogu.com/hmforum/viewtopic.php?f=9&t=26760).
- The rest of the English text is an unofficial translation by Claude. The adventure characters keep their Japanese names.

## Credits

- **fursoftware:** project
- **Claude (Anthropic):** programming, translation and testing
- **mGBA**, used for testing

This is an unofficial, non-commercial fan project. It is not affiliated with or endorsed by Nintendo, Shogakukan, Ritsuko Kawai or the other rights holders.
Hamtaro, the e-Reader and the card programs belong to their respective owners.
