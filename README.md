# Justine Mendoza Video Editor Job Application Portfolio

A responsive HTML/CSS portfolio for entry-level and junior video editing opportunities.

## About

This portfolio presents Justine Mendoza as a job-ready video editor candidate with experience in:

- Wedding highlight editing
- Business advertisements
- Commercial video content
- Short-form social media content

The site is built with only HTML and CSS and is ready for GitHub Pages.

## Tools Highlighted

- CapCut
- Canva
- Adobe Photoshop
- Microsoft Office

## Project Structure

```text
.
├── index.html
├── assets/
│   ├── images/
│   │   └── justine-mendoza-photo.jpg
│   └── videos/
│       ├── business-ads.mp4
│       ├── commercial-ads.mp4
│       ├── social-media-short-video.mp4
│       └── wedding-highlight-video.mp4
└── README.md
```

## GitHub Pages Setup

1. Create a new GitHub repository.
2. Upload the contents of this folder, not the folder itself.
   - Correct: `index.html` is visible immediately in the repository file list.
   - Wrong: `github-ready/index.html` is inside a folder in the repository.
3. Go to `Settings` > `Pages`.
4. Under `Build and deployment`, select:
   - Source: `Deploy from a branch`
   - Branch: `main`
   - Folder: `/root`
5. Save and wait for GitHub Pages to publish the site.

## Fixing GitHub Pages 404

If GitHub Pages says it cannot find the homepage, check that the repository root contains:

```text
index.html
assets/
README.md
```

The file must be named exactly `index.html` in lowercase. If it is inside another folder, move it to the repository root.

## Notes

- This lightweight GitHub Pages version does not include MP4 files because video files can be too large for GitHub upload.
- The profile photo is embedded directly in `index.html` so it will still display even if the image folder is not uploaded correctly.
- YouTube links are included for viewing work samples.
- `Request File` links open an email draft so recruiters can request a file copy.
- If you later upload videos to Google Drive, replace the `Request File` email links in `index.html` with public Google Drive share links.
- The site uses link-only video access instead of embedded players to avoid playback errors.
- The portfolio is written for HR screening, entry-level roles, junior editor roles, internships, and production support opportunities.
