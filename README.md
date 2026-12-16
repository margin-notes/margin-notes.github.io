# Margin Notes

Home page for Margin Notes: textbooks, told as documentaries. Free documentary-style videos and printable study guides for open textbooks, one chapter at a time.

Site: https://margin-notes.github.io/
Videos: https://www.youtube.com/channel/UCAHvEdP9hq68DnYz4_PdyZA

## How subjects work

Each subject is its own repository in this account (for example `us-history`), and GitHub Pages serves it at `https://margin-notes.github.io/<repo-name>/`.

To add a subject:

1. Create the subject's repository and turn on Pages for it (Settings > Pages > Deploy from branch `main`, folder `/`).
2. Copy the U.S. History card in `index.html`, change its link, image (`img/<subject>.jpg`, 1280x540), eyebrow, title and blurb.
3. Have the subject's site build write a `subject.json` next to its `index.html`: `{"chapters": 32, "videos": 7, "guides": 13}`. The card reads it to show the counts and progress bar, so the home page never needs editing for new chapters.

## Credits

Every video and study guide is adapted from a free, openly licensed OpenStax textbook. Each subject's page credits its book, authors and license. OpenStax is not affiliated with these videos and study guides and does not endorse them.

The U.S. History card image shows details from public-domain paintings used in the chapter thumbnails: the Armada Portrait of Elizabeth I, Emanuel Leutze's *Washington Crossing the Delaware*, John Gast's *American Progress*, and Currier & Ives's *The Levee, New Orleans* (1884).
