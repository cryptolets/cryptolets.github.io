# Cryptolets website

Jekyll source for cryptolets.org.

## Preview

1. Install the gems: `bundle install`.
2. Start the server: `bundle exec jekyll serve`.
3. Open http://localhost:4000.

## Edit the content

Most content is data. For usual updates, you edit a YAML file, not HTML.

| To change | Edit this file |
|---|---|
| News (home page box and News page) | `_data/news.yml` |
| Program overview cards | `_data/programs.yml` |
| Repository cards | `_data/repos.yml` |
| Team members | `_data/team.yml` |
| Publications | `_data/publications.yml` |
| Speaker series talks | `_data/talks.yml` |
| Tutorials and workshops | `_data/events.yml` |
| Industry board | `_data/board.yml` |
| Navigation links | `_data/navigation.yml` |
| ISCA 2026 schedule | front matter of `pages/isca-2026.html` |
| Other page text | `pages/*.html` |
| Colors | top of `assets/css/style.css` |

- Put the newest talk, event or paper at the top of its file. News is sorted by date, so its order does not matter.
- A link that starts with `/` stays on this site. Other links open in a new tab.
- Photos go in `assets/img/people/`. Set `photo:` to the file name without `.jpg`.

## Deploy

Push to `main`. GitHub Pages updates the site in one or two minutes. Preview the site before you push.
