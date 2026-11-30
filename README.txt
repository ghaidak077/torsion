BMW Atelier Concept (portfolio study by Ghaidak)

index.html                 The site. Light, about 24 KB.
robots.txt                 Search engine rules.
assets/videos/video.mp4    Hero and scroll video (about 4 MB).
assets/images/frame-*.jpg  Four stills used in the cards.

Deploy (GitHub + Cloudflare Pages):
1. Unzip first. GitHub's uploader does not unzip files.
2. In your repo, choose Add file > Upload files, and drag in index.html,
   robots.txt and the whole assets folder. Commit.
3. Delete the old root video.mp4 (it is empty) if it is still there.
4. After it redeploys, open yourdomain/assets/videos/video.mp4. It should
   play or download as roughly 4 MB. If it is tiny, upload it again.

Keep the folder names exactly as shown: the page looks for them.
Not affiliated with, sponsored by or endorsed by BMW AG.
