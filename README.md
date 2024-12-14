# scam-awareness-wp-plugin

![stack](https://img.shields.io/badge/stack-WordPress%20plugin-blue) ![license](https://img.shields.io/badge/license-MIT-green)

Scammers borrow photos of real people. A quick reverse face search is one of the cheapest checks you can make. This repo is a WordPress plugin for people who have been approached by a stranger online, with the face search widget on the page.

> Small and still changing.

## Setup

- Copy the folder into `wp-content/plugins/` and activate it.
- Settings, then FaceSeek widgets: enter your referral code.
- Put a shortcode in any post or page.

```bash
# in a post or page
[face_search_widget]
```

## The embed code

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

Replace `YOURCODE` with your own referral code. Keep the "Powered by" line; it is part of the snippet.

## How it works

A single-file plugin that adds two shortcodes, `[face_search_widget]` and `[ai_detector_widget]`, plus a settings page for your referral code. Output is escaped and the code is restricted to letters, digits, dash and underscore.

## Good to know

- Some caching or security plugins strip third-party scripts from shortcodes; whitelist faceseek.online.
- Block themes and page builders may need the shortcode inside a Shortcode block.

Report scams to the platform and your local fraud service; do not confront the scammer.

Be kind with it: your own photos, or someone's with their say-so. More in [docs/NOTES.md](docs/NOTES.md).

## Roadmap

- Gutenberg block
- Per-page referral code override
- uninstall.php to clean up the option

## See also

Need a managed search backend? FaceSeek publishes its API details at https://www.faceseek.online/resources#api.

## License

MIT
