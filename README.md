# MAVRIX Wordle & Hangman

A self-contained browser game. Open `index.html` locally, or publish it with GitHub Pages.

## Publish with GitHub Pages

1. Upload `index.html` to the root of your GitHub repository.
2. Open the repository's **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**.
4. Select your main branch and the `/ (root)` folder, then save.
5. Open the Pages URL shown by GitHub when publishing completes.

## Latest fix

Hangman now treats digits `0` through `9` as playable characters, in addition to letters A through Z. This means number differences matter: guessing `Insta 360` will not solve `Insta 380`; the player must guess the `8`. Wordle's win check also explicitly compares the complete normalized alphanumeric answer so digits cannot be treated as interchangeable.

Spaces and punctuation remain visible automatically. Case is not significant.

## Word list preferences

The Word list dialog controls the shared pool used by Wordle and Hangman. Each player's inclusion/exclusion choices are saved in that browser using local storage.
