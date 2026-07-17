# Arvin Vaziry — personal website

A small static site. No build step: every file is plain HTML/CSS. It runs as-is
on GitHub Pages.

## Files

```
index.html        Home (bio, research, publications, contact)
writing.html      List of notes & essays
talks.html        Presentations, slides, embedded videos
travel.html       Photo gallery
style.css         All the styling — edit colours & fonts here once
posts/            One HTML file per note/essay
  example-note.html   (a template you can copy)
assets/
  img/            Travel photos go here
  slides/         Presentation PDFs go here
```

## How to add things

**A new essay/note**
1. Copy `posts/example-note.html`, rename it (e.g. `posts/turing-patterns.html`).
2. Edit the title and content. Math works with `$...$` and `$$...$$`.
3. On `writing.html`, copy one `<a class="entry">…</a>` block and point it at your new file.

**A new talk**
1. Put the slide PDF in `assets/slides/`.
2. On `talks.html`, copy a `<div class="talk">…</div>` block and edit it.
3. For a video: upload it to YouTube (set it to *Unlisted* if you want it private),
   copy the video ID, and paste it into the `iframe` src after `/embed/`.
   Don't commit large video files to the repo — GitHub caps files at 100 MB.

**A travel photo**
1. Drop the image in `assets/img/` (resize to ~1600px wide first — keeps the site fast).
2. On `travel.html`, copy a `<figure class="shot">` block and point `src` at your file.

## Things to replace before publishing
- `yourusername` in the GitHub links
- The email address (check it's the one you want)
- The Foresight / project links
```
