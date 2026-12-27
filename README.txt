MAVRIX Wordle & Hangman — updated build

Files
- index.html: the complete static game. No build step or external library is needed.
- The game has one shared word bank for Wordle and Hangman.
- The word "do" has been added to the shared bank (86 entries total).
- Wordle now explicitly handles Enter on the guess field using form.requestSubmit().
- The footer displays "Credit to The Spoy" at the bottom-right on desktop.

GitHub Pages
1. Create or open your GitHub repository.
2. Upload index.html to the repository root (replace the previous index.html).
3. In the repository, open Settings > Pages.
4. Under Build and deployment, choose Deploy from a branch.
5. Select your main branch and the /(root) folder, then save.
6. Open the Pages URL shown by GitHub after deployment.

Verification performed
- JavaScript syntax check passed.
- Browser test passed: entering lowercase "do" and pressing Enter submits one guess and solves a test round with answer "do".
- Word list shows 86 entries and includes "do".
- Hangman initializes with all 26 letter buttons.
- No browser JavaScript errors were reported during the tests.

The screenshots supplied separately show the home screen and credit, the word list, a solved "do" Wordle test, and the Hangman screen.
