THE SHOWDOWN — GitHub Pages starter site

CONTENTS
- index.html: the complete single-page website
- videos/: place the eight MP4 files here

VIDEO FILE NAMES
Dance:
  dance-royals.mp4
  dance-superstars.mp4
  dance-icons.mp4
  dance-legends.mp4

Act:
  act-royals.mp4
  act-superstars.mp4
  act-icons.mp4
  act-legends.mp4

IMPORTANT
1. Use MP4 videos encoded with H.264 video and AAC audio for broad browser compatibility.
2. The HTML is already wired to the filenames above. Rename your videos to match, or update the source paths in index.html.
3. GitHub rejects individual regular Git files larger than 100 MB. Keep the repository/site lightweight; if a video is over that limit or you expect many viewers, host the videos with a video-storage/CDN provider and use those URLs in the <source src="..."> entries.
4. Do not put private or confidential videos in a public GitHub repository. Anyone can view and download publicly hosted video files.

PUBLISH WITH GITHUB PAGES
1. Create a public repository (for example, the-showdown).
2. Upload index.html and the videos folder with all eight video files.
3. Open repository Settings > Pages.
4. Under Build and deployment, choose Deploy from a branch.
5. Select main and /(root), then Save.
6. Wait for deployment. GitHub will show the published website URL in the Pages section.

The website is a single page. All eight video players appear directly on it; visitors do not need to open another page to watch.
