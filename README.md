# WildBird Chiropractic & Wellness blog

Articles for WildBird Chiropractic & Wellness, served by GitHub Pages.

Once the Cloudflare Worker goes live, the canonical public URL will be
https://www.wildbirdchiro.com/blog/. The GitHub Pages project URL at
https://flpontilho-sketch.github.io/wildbird-blog/ serves only as the Worker's
origin. The Worker maps `/blog/<rest>` to `/wildbird-blog/<rest>` on that origin.
Direct visits to the origin will have broken links and styling because generated
URLs use `/blog/`. Merge the canonical URL change only when the Worker route is
ready to go live in the same window.

- Banyan publishes approved posts to `_articles/` through its GitHub App. Please do not edit posts here: change them in Banyan, where a clinic administrator approves every version.
- This repository is public. It holds only published articles and the page layout. No keys, drafts or patient information belong here.
- Earlier versions stay in the history even after an article is withdrawn.
