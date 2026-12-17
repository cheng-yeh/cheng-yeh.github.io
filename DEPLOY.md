# Deploying to cheng-yeh.github.io

The site is plain static files. There is no build step and no bundler: `index.html` holds the markup, the styles and the script, and everything else sits beside it. Edit, commit, push.

## What is in this folder

| File | Purpose |
| --- | --- |
| `index.html` | The whole page |
| `assets/img/` | Portrait and figures |
| `assets/video/gallery-loss.mp4` | The looping clip for the EEG-to-image entry |
| `assets/fonts/` | Source Sans 3, the one typeface of the page, self-hosted, with its SIL Open Font License file |
| `assets/Cheng-Yeh-Chen-CV.pdf` | The CV the page links to. It is now the one-page NeuroAI resume, saved under the same file name the old CV had, so it replaces that file and existing links keep working |
| `favicon.svg`, `apple-touch-icon.png` | Icons |
| `og.png` | 1200×630 social preview card |
| `404.html` | Not-found page |
| `robots.txt`, `sitemap.xml`, `.nojekyll` | Same roles as before |
| `llms.txt` | A plain-text summary of the page for AI tools that look for one. Update it when the highlights change |

## Steps

```bash
git clone git@github.com:cheng-yeh/cheng-yeh.github.io.git
cd cheng-yeh.github.io

# Bookmark the site as it is now, so it is easy to find later
git tag previous-site

# Copy the CONTENTS of this folder over the repo root
cp -R /path/to/this-folder/. .

git add -A
git commit -m "New site: white single-page profile"
git push origin master previous-site
```

Git keeps every earlier commit, so the previous site stays in the repo's history, and the `previous-site` tag points at it. To look at it, run `git checkout previous-site` (and `git checkout master` to return). To put it back online, run `git revert HEAD` and push.

If you copied an earlier version of this folder into the repo, six pictures are no longer used and can be deleted from `assets/img/`: `dta.webp`, `sauna.webp`, `cortical-flow.webp`, `brain-proxy.webp`, `lovif-0072-original.jpg` and `lovif-0072-reconstructed.jpg`. `git add -A` records the deletions.

Pages keeps serving from `master` / root, as it does now. Files that are in the repo but not in this folder (`LICENSE`, `_bibliography/`, `.gitignore`) are left alone.

## Where each figure comes from

| File | Source |
| --- | --- |
| `loop.webp` | Redrawn from the talk "Aligning brains and transformers", slide 37, with larger type. The brain drawing is cut from that slide; the rest is drawn by `make_loop.py` |
| `mindtransformer-fig1.webp` | The Mind's Transformer, Figure 1 (rendered from the paper PDF) |
| `gallery-loss.mp4`, `gallery-loss-poster.jpg` | Competition talk "Every training image is a wrong answer", the reveal on slide 3, cropped to the figure and looped |
| `lovif-0023-original.jpg`, `lovif-0023-reconstructed.jpg` | The hardest test image of the LoViF challenge, 0023, and our decoded submission for it, both at full resolution (1024×1536). Saved from your two PNG files as high-quality JPEG so the page stays light |
| `sns-fig1.webp` | EEG Does Not Spell What You Read, Figure 1 |
| `cheng-yeh-chen.jpg`, `cheng-yeh-chen-square.jpg` | The portrait from the previous site. The square crop is used on phones |

## Changing things later

- **Swap a figure.** Replace the file in `assets/img/` with one of the same name. If its proportions change, update the `width` and `height` attributes on its `<img>` in `index.html`.
- **Compression demo.** The two `lovif-0023-*.jpg` files sit side by side. Left alone, the pair tours three spots (zoom in, hold, zoom out, next spot) and repeats; the first click ends the tour, and from then on a click zooms both pictures in at that spot and the next click zooms back out. The three spots are `data-spots` on `<div class="zoompair">`, each an `x,y` pair given as fractions of the width and height. The labels on the pictures are plain text in the two `<span class="tag">` elements: the original PNG is 4,721,755 bytes (4.7 MB) and our compressed file is 1,746 bytes (1.7 KB), about 2,700 times smaller. To show another image, replace both files under the same names (keep the two the same pixel size) and update the labels.
- **Recent results at the top.** They are the three items of `<ul class="results">` in the header. The same results appear under Honors in the Background section.
- **Awards.** A line with `class="honor"` is shown in the award color. Each selected work can have one under its venue.
- **EEG-to-text paper.** It is listed as an ICLR 2027 paper, second under Selected work and first under Publications. Its author line is still to be added: the byline is in `<article id="eeg-to-text">`, and the Publications entry is the first `<li>` in the list.
- **Adding a work.** Copy one `<article class="work">…</article>` block and edit it. The order in the file is the order on the page.

## Analytics

The head loads Plausible for `cheng-yeh.github.io`, as the previous site did. It does nothing until the site exists at plausible.io. Delete that one `<script>` line to remove it.
