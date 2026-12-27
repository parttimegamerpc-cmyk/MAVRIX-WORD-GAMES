# MAVRIX Wordle & Hangman

A static, GitHub Pages-ready word game collection. Both Wordle and Hangman draw random answers from the same editable word bank.

## What's included in this build

- **89 total entries** in the shared word bank. The standalone entry `do` has been removed, and `xbox`, `playstation`, `pc`, and `29 jumps` have been added.
- **82 entries enabled by default.** These seven begin unticked: `Iowcatalyst`, `Worstplayeral`, `ToastedPotato73`, `IPwandz`, `Franki`, `Fury of Jehu`, and `elivatte`.
- Open **Word list** to search and tick/untick entries. Unticked entries are excluded from random answers in both games. Changes are saved in the browser on that device.
- Player-name rule: player names are listed without their team tags.
- Orange theme and the footer credit **“Credit to The Spoy”** are retained.

The removed `do` entry cannot be selected as a mystery answer. Wordle still accepts short text as a guess, because guesses may be shorter than the answer.

## Publish with GitHub Pages

1. Create or open your GitHub repository.
2. Upload `index.html` to the repository root (replace the old file).
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select your main branch and the `/(root)` folder, then save.
6. Open the Pages URL GitHub displays after deployment.

No build step or external libraries are required; the game runs from `index.html`.
