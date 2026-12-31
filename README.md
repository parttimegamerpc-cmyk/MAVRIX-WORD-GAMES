# MAVRIX Guess the Rider clips

Put your riding videos in this folder (`rider clips/` at the root of your GitHub Pages repository).

## File naming

Name each file using this pattern:

`rider1_Rider Name.mp4`

The number after `rider` is ignored. Everything after the underscore and before the file extension becomes the answer. For example:

- `rider1_Jack Smith.mp4` → **Jack Smith**
- `rider2_Tom Brown.webm` → **Tom Brown**

Supported video extensions: `.mp4`, `.webm`, `.mov`, `.m4v`.

## Automatic discovery

On a standard public GitHub Pages address such as `owner.github.io/repository/`, the game detects the owner and repository from the page URL and asks GitHub's public Contents API for the files in this folder. You do not need to update the game code for each new clip.

The GitHub repository must be public for this browser-only lookup to work without a sign-in. The folder must be named exactly `rider clips`.

## If your site uses a custom domain

The website also supports a root-level `rider-clips.json` file. Add an entry for each clip, using paths relative to the website root:

```json
{
  "clips": [
    {
      "file": "rider clips/rider1_Jack Smith.mp4",
      "answer": "Jack Smith"
    }
  ]
}
```

The included `rider-clips.json` is an empty starter template. The game checks it as a fallback if automatic folder discovery is not available.

## Notes

- Keep the clips publicly viewable so the browser can play them.
- The rider's name is visible in the filename and in the page's downloaded JavaScript/network data; this is a casual guessing game, not a secure answer system.
- Large video files may hit GitHub repository or Pages limits. Compress clips appropriately and keep them within GitHub's current limits.
