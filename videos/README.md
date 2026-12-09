# Why Pharmanex videos

The five gray boxes on `why-pharmanex.html` are placeholders. Each one has a `data-video` attribute and an HTML comment naming the file that belongs there. Add the mp4 to this folder using that exact name — do not point a `<video>` element at a file until it is here, or the page will show a broken player.

| Placeholder | Filename | Present now |
| --- | --- | --- |
| Pharmanex Intro | `pharmanex-intro.mp4` | yes, with `pharmanex-intro-poster.jpg` |
| PDR Intro | `pdr-intro.mp4` | yes, with `pdr-intro-poster.jpg` |
| Lester Packer Intro | `lester-packer-intro.mp4` | yes, with `lester-packer-intro-poster.jpg` |
| Biophotonic Scanner Intro | `biophotonic-scanner-intro.mp4` | poster only (`biophotonic-scanner-intro-poster.jpg`); mp4 still waiting |
| Discovery Channel Intro | `discovery-channel-intro.mp4` | poster only (`discovery-channel-intro-poster.jpg`); mp4 still waiting |

When a file is in place, replace that placeholder’s label with a video element whose `src` is the matching `videos/…mp4` path. Leave the `data-video` attribute so the filename stays obvious.
