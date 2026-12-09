# Why Pharmanex videos

The videos used on `why-pharmanex.html` are in this folder. Each player keeps a `data-video` attribute and an HTML comment naming the file, and the `<video>` `src` matches that name. Lester Packer Intro is in this folder and is not used on the page.

| Placeholder | Filename | Present now |
| --- | --- | --- |
| Pharmanex Intro | `pharmanex-intro.mp4` | yes, with `pharmanex-intro-poster.jpg` |
| PDR Intro | `pdr-intro.mp4` | yes, with `pdr-intro-poster.jpg` |
| Lester Packer Intro | `lester-packer-intro.mp4` | file and poster are here; not used on the page |
| Biophotonic Scanner Intro | `biophotonic-scanner-intro.mp4` | yes, with `biophotonic-scanner-intro-poster.jpg` |
| Discovery Channel Intro | `discovery-channel-intro.mp4` | yes, with `discovery-channel-intro-poster.jpg` |

When a file is in place, replace that placeholder’s label with a video element whose `src` is the matching `videos/…mp4` path. Leave the `data-video` attribute so the filename stays obvious.
