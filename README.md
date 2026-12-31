<img src="assets/icon.svg" width="64" height="64" alt="">

# Personal site

The portfolio of Unax Martinez ([ChoiceZero](https://github.com/ChoiceZero)): projects, latest builds and contact links.

Live at <https://choicezero.github.io/personal-site/>.

It is plain HTML, CSS and a little JavaScript, with no dependencies to install and no build step.

## Run it

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Files

| Path | Contents |
| --- | --- |
| `index.html` | All the content and the script |
| `style.css` | All the styles |
| `assets/` | Photo, app icons, screenshots and the Inter font |

## Edit it

Everything lives in `index.html`.

- **Add a project:** add an item to one of the lists under "Stuff I built": the featured cards, the list below them, or "Show more".
- **Add a build:** add an item to "Latest builds" with `data-repo` set to the name of a ChoiceZero repository.

## Live data

| What | Source | Fallback in the HTML |
| --- | --- | --- |
| Version and date of each build | GitHub releases API | The text and `datetime` of each card |
| Contribution graph and total | [github-contributions-api](https://github.com/grubersjoe/github-contributions-api) | `data-levels` and the number next to the graph |

The GitHub API allows 60 unauthenticated requests per hour per IP address, and each visit uses one per build card. Past that limit, the cards show the fallback.

## Credits

Inter is licensed under the [SIL Open Font License](assets/fonts/inter-LICENSE.txt).

Created in [T3 Code](https://t3.codes).
