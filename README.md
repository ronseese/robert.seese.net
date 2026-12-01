# robert.seese.net

The personal website of **Robert R. Seese (1937–2025)**: artist, fly fisherman, model builder, ham radio operator (KB6IEC) and 48-year aerospace man from Green Valley, Arizona.

Robert designed and built this site himself and last updated it in 2016. It holds his oil paintings, photography, clay sculptures and wooden models, along with his own notes about each. The family keeps it online as a memorial.

**Live site:** https://robert.seese.net

## Guiding principle

Keep the site **as Robert left it**: his design, his layout and his words. Changes should be limited to gentle repairs, such as broken links or images, and to the family's memorial note on the homepage.

- His paintings have been dispersed to family and are **not for sale**. Don't add sales or "make an offer" links.
- Don't add email or contact links. His old address no longer works, and robert@seese.net does not receive mail.

## Hosting

- **GitHub Pages** builds the site from the root of the `main` branch. Any push to `main` updates the live site within a minute or two.
- **Custom domain:** `robert.seese.net`, set in the [CNAME](CNAME) file. HTTPS is enforced.
- **Domain renewal:** `seese.net` must stay registered (auto-renew on) or the site goes offline.

## What's live and what's legacy

The pages visitors reach from the menu:

| Page | Contents |
| --- | --- |
| [index.html](index.html) | Homepage: memorial note and his first oil painting (Rembrandt, 1979) |
| [statement.html](statement.html) | "My Interests": his bio, fishing, travel, art, hobbies |
| [catalog3/index1–4.html](catalog3/) | Painting gallery, 65 paintings; each links to a detail page in `catalog3/source/` |
| [photos.html](photos.html), `photo1–6.html` | Photography |
| [sculptures.html](sculptures.html), `ellen1–3.html`, `horse1–2.html` | Wet clay sculptures |
| [models.html](models.html), `model1–8.html` | Wooden ship and airplane models |
| [learnerscorner.html](learnerscorner.html) | Painting tips for beginners |

Everything else, such as `catalog3a/`, `catalog3/source/alt_files/`, `html5.html`, `index0a.html`, test pages and duplicate images, is Robert's older working copies and practice files. Visitors don't see them, and they are kept as part of his work. `robots.txt` keeps the duplicate `catalog3a/` copy out of search engines.

## Search engines

- [sitemap.xml](sitemap.xml) lists the 93 live pages, and [robots.txt](robots.txt) points to it. If you add or rename a page, add it to the sitemap.
- The site is verified in Google Search Console. **Do not delete `google535ccc262e47312b.html`**, or the site will lose its verification.
- Every live page has a descriptive `<title>`, a meta description and a canonical link. The homepage also carries schema.org `Person` data.

## Notes for editing

- **Filenames are case-sensitive on GitHub Pages.** `002a.JPG` and `002a.jpg` are different files there, even though Windows and macOS treat them as the same. Match the exact case when referencing images.
- Most files use Windows line endings (CRLF), and some start with a UTF-8 byte-order mark. Preserve both so diffs stay small.
- His styles live mainly in [styles2.css](styles2.css) (main pages) and [catalog3/styles2.css](catalog3/styles2.css) (gallery). A few stylesheets referenced in the HTML (`button.css`, `menu.css`, `catstyles.css`, `css3stylecat.css`) were never in the repo. They have been left as is, because adding them would change how his pages look.

## 2026 restoration

In December 2026 the family made these changes:

- Removed the "paintings for sale" links and the broken email links and forms
- Fixed broken thumbnails caused by filename case mismatches, restored the missing "Arizona Hill" image and un-stretched six distorted painting images
- Removed the outdated "Internet Explorer 11" note
- Added the memorial note to the homepage and replaced the auto-generated date with "Last updated by Robert: 2016"
- Added the sitemap, robots.txt, page titles, descriptions and structured data for search engines

The full history is in `git log`.

---

© 2009, 2016 Robert Seese. All rights reserved.
