# nabajitb.github.io

Personal website: **https://nabajitb.github.io**

Built with Jekyll and hosted on GitHub Pages.

```bash
bundle install && bundle exec jekyll serve
```

## Layout

| Path | What it holds |
| --- | --- |
| `index.md`, `cv.md`, `blogs.md` | The top-level pages |
| `projects/` | Project pages (the PIK3CA thesis page, with its own `assets/css/pik3ca.css` and `assets/js/pik3ca.js`) |
| `_data/` | Projects, experience, publications and talks, as YAML |
| `_blogs/` | Posts, imported from [Medium](https://medium.com/@nabbo) and [Substack](https://nabbo.substack.com) weekly by `scripts/import_posts.py` |
| `assets/data/pik3ca/` | Structures and results the thesis page's charts and 3D viewers load |

## Reading and Books

Both home-page lists come from Bluesky posts by `bluesky.handle` (`_config.yml`), read in the browser by
`assets/js/reading.js` from Bluesky's public API, so new, edited or deleted posts show with no
rebuild. The result is kept in the browser for 2 minutes (`CACHE_MIN`), so a returning visitor sees a new post up to
2 minutes late. Each list stays hidden until it has something to show.

- **Reading**: the five newest posts (more behind "Show more") tagged `#reading` (`bluesky.tag`) that link a paper, article or anything else.
- **Books**: posts linking a Goodreads (or StoryGraph / Open Library) book page. Start a book with
  `The Gene by Siddhartha Mukherjee #reading <link>`; finish it by posting the same book with `#completed`
  (`bluesky.done_tag`). The two posts pair up by the book's Goodreads id, and the list shows "since Jun '26" while
  reading and "Jun–Sep '26" once finished. Without "by Author", the title comes from the link card.

## Photos

`/photos/` lists the frames in `_data/photos.yml`; the files are `assets/images/photos/NNN.webp`. Each tile offers two
thumbnail widths, `thumbs/` (640px) and `thumbs-400/` (400px, what a phone's three-column wall takes). After adding a
photo, run `python3 scripts/make_photo_thumbs.py` to write the missing thumbnails; the build check fails if one is
missing.

## Writing

`scripts/import_posts.py` reads the Medium and Substack feeds (Substack's lists articles only, not Notes) and needs Pillow (`pip install pillow`). It saves each post's images as WebP with their
width and height, plus `og.jpg` (the first image as JPEG) for link previews. An image with a caption takes the caption
as its alt text; one without gets `alt=""`, so write that description by hand in the post. Existing posts are
skipped, so hand edits stay.

A canonical link tells search engines which copy of a post is the original. For a Medium post it points at this
site (jekyll-seo-tag's default). Medium points at itself unless told otherwise, so for each story set Story
settings → Advanced settings → "Customize canonical link" to the post's address here; search engines then treat this
site's copy as the original. Substack has no such setting, so a Substack article is imported with `canonical_url`
set to its Substack address: the copy here names Substack as the original.

## Builds

GitHub Pages builds `master` with its own Jekyll (the `github-pages` gem, Jekyll 3.x) and ignores the `Gemfile`,
which is only for running the site locally. `.github/workflows/build.yml` runs that same Pages build on every pull
request and push, so an error shows up as a failed check.

`/cv/` is the CV page. `assets/Nabajit-Borah-CV.pdf` is the PDF, linked from the home-page `cv` pill; to update it,
replace that file and keep its name. The old `/work/` and `/publications/` URLs redirect to `/cv/`.

## PIK3CA sampling trajectories

The four looping viewers on the thesis page (`assets/data/pik3ca/traj/`) are made by `scripts/pik3ca_traj/`:

- `pod/`: GPU runs. `px_traj.py` and `bz_traj.py` wrap `protenix pred` / `boltz predict` and save every 4th diffusion step;
  the `run_*.sh` scripts set up one conda env per tool under `/nabajit` and run the inputs in `pod/inputs/` (MSAs not
  included). DiffDock-L needs its receptor split into two chains (ESM embeds at most 1022 residues) and `dd_fix.sh`, since
  its `environment.yml` installs only the last pip block.
- `traj_frames.py`: puts each run in the crystal frame and counts distance and clashes per step (`flowdock_traj.py` makes
  the FlowDock input; `pose_eval.py` holds the crystal references and expects the thesis folder, `BENCH`).
- `build_site_assets.py <thesis dir> <site dir>`: writes the page data; `SHOWN_TRAJ` picks the runs shown.

## Link previews

`assets/og.png` is the default link-preview card. The thesis page has its own, made by:

```bash
python3 scripts/make_og.py --fonts DIR   # DIR: Fraunces.ttf, PlexMono-Regular.ttf, PlexMono-Medium.ttf from github.com/google/fonts
```

## Favicon

The "n_" monogram (`assets/favicon.svg`, `favicon-32.png`, `apple-touch-icon.png`) is drawn from the Fraunces "n" by
`python3 scripts/make_favicon.py --fonts DIR`, with the same fonts folder as above.
