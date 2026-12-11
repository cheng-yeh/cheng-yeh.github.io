# Deploying to cheng-yeh.github.io

The site is plain static files. There is no build step and no bundler: `index.html` holds the markup, the styles and the script, and everything else sits beside it. Edit, commit, push.

## What is in this folder

| File | Purpose |
| --- | --- |
| `index.html` | The whole page |
| `assets/img/` | Portrait and figures |
| `assets/video/gallery-loss.mp4` | The looping clip for the EEG-to-image entry |
| `assets/fonts/` | Source Sans 3, the one typeface of the page, self-hosted, with its SIL Open Font License file |
| `assets/Cheng-Yeh-Chen-CV.pdf` | The CV the page links to. It is the file already in the repo, unchanged. Replace it when the new CV is ready |
| `favicon.svg`, `apple-touch-icon.png` | Icons |
| `og.png` | 1200×630 social preview card |
| `404.html` | Not-found page |
| `robots.txt`, `sitemap.xml`, `.nojekyll` | Same roles as before |
| `llms.txt` | A plain-text summary of the page for AI tools that look for one. Update it when the highlights change |

## Steps

```bash
git clone git@github.com:cheng-yeh/cheng-yeh.github.io.git
cd cheng-yeh.github.io

# Copy the CONTENTS of this folder over the repo root
cp -R /path/to/this-folder/. .

git add -A
git commit -m "New site: white single-page profile"
git push origin master
```

Pages keeps serving from `master` / root, as it does now. Files that are in the repo but not in this folder (`LICENSE`, `_bibliography/`, `.gitignore`) are left alone.

## Where each figure comes from

| File | Source |
| --- | --- |
| `loop.webp` | Talk "Aligning brains and transformers", slide 37 |
| `mindtransformer-fig1.webp` | The Mind's Transformer, Figure 1 (rendered from the paper PDF) |
| `gallery-loss.mp4`, `gallery-loss-poster.jpg` | Competition talk "Every training image is a wrong answer", the reveal on slide 3, cropped to the figure and looped |
| `lovif-0072-original.jpg`, `lovif-0072-reconstructed.jpg` | Frozen Decoder, Better Bits, Figure 2, test image 0072 (the two images embedded in the paper PDF, 793×528) |
| `sns-fig1.webp` | EEG Does Not Spell What You Read, Figure 1 |
| `dta.webp`, `sauna.webp`, `cortical-flow.webp`, `brain-proxy.webp` | Talk slides 25, 28, 53 and 54 |
| `cheng-yeh-chen.jpg`, `cheng-yeh-chen-square.jpg` | The portrait from the previous site. The square crop is used on phones |

## Changing things later

- **Swap a figure.** Replace the file in `assets/img/` with one of the same name. If its proportions change, update the `width` and `height` attributes on its `<img>` in `index.html`.
- **Compression demo.** The slider compares the two `lovif-0072-*.jpg` files. Higher-resolution versions with the same names work as they are; raise `max-width:793px` in the `.narrow` rule to let them grow. To use your own zoom animation instead, replace the `<div class="frame compare-frame">…</div>` block inside `<article id="compression">` with a `<video>` like the one in `<article id="eeg-to-image">`, and delete the "Compare slider" part of the script.
- **Recent results at the top.** They are the three items of `<ul class="results">` in the header. The same results appear under Honors in the Background section.
- **Awards.** A line with `class="honor"` is shown in the award color. Each selected work can have one under its venue.
- **When the EEG-to-text paper is accepted.** Change its byline, `Manuscript under review, 2026`, to authors and venue in the same form as the other entries, and add it to the Publications list.
- **Adding a work.** Copy one `<article class="work">…</article>` block and edit it. The order in the file is the order on the page.

## Analytics

The head loads Plausible for `cheng-yeh.github.io`, as the previous site did. It does nothing until the site exists at plausible.io. Delete that one `<script>` line to remove it.
