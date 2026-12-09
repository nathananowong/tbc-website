# Why Pharmanex videos

The five gray boxes on `why-pharmanex.html` are placeholders. Each one has a `data-video` attribute and an HTML comment naming the file that belongs there. Add the mp4 to this folder using that exact name — do not point a `<video>` element at a file until it is here, or the page will show a broken player.

| Placeholder | Filename |
| --- | --- |
| Pharmanex Intro | `pharmanex-intro.mp4` |
| PDR Intro | `pdr-intro.mp4` |
| Lester Packer Intro | `lester-packer-intro.mp4` |
| Biophotonic Scanner Intro | `biophotonic-scanner-intro.mp4` |
| Discovery Channel Intro | `discovery-channel-intro.mp4` |

When a file is in place, replace that placeholder’s label with a video element whose `src` is the matching `videos/…mp4` path. Leave the `data-video` attribute so the filename stays obvious.
