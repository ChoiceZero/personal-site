<img src="assets/icon.svg" width="64" height="64" alt="">

# Personal site

Portfolio of Unax Martinez ([ChoiceZero](https://github.com/ChoiceZero)): projects, latest builds and contact links.

Plain HTML and CSS with no build step. Run it with:

```bash
python3 -m http.server 8000
```

To add a project, edit `index.html`. The "Latest builds" cards show the newest GitHub release of the repo named in `data-repo`; the version and date in the HTML are the fallback when the API can't be reached. The contribution graph works the same way, with data from [github-contributions-api](https://github.com/grubersjoe/github-contributions-api) and a fallback in `data-levels`.

Inter is licensed under the [SIL Open Font License](assets/fonts/inter-LICENSE.txt).

Created in [T3 Code](https://t3.codes).
