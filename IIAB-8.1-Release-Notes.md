<!--TBA: Expected in ?? 2022.

For now, please see the [IIAB 7.2 Release Notes](https://github.com/iiab/iiab/wiki/IIAB-7.2-Release-Notes).-->

### _DRAFT_

[Internet-in-a-Box (IIAB)](https://internet-in-a-box.org) version 8.1 will build upon [IIAB 8.0](https://github.com/iiab/iiab/wiki/IIAB-8.0-Release-Notes), and is expected in 2023 ([Roadmap Ideas](https://github.com/iiab/iiab/wiki/IIAB-8.0-Release-Notes#what-might-future-versions-bring), [GitHub Milestone](https://github.com/iiab/iiab/milestone/9)) in service of DIY digital libraries for schools, clinics and communities across all corners of the planet.

See our Frequently Asked Questions ([FAQ.IIAB.IO](https://wiki.iiab.io/go/FAQ)) and consider installing a pre-release today:

# &nbsp; 🍓 <a href=https://download.iiab.io>download.iiab.io</a> 🍓

Do you have great ideas for [helpful Internet-in-a-Box videos?](https://www.youtube.com/channel/UC0cBGCxr_WPBPa3IqPVEe3g)

Please do connect with your suggestions, and [join us in making this major release happen!](https://internet-in-a-box.org/contributing.html)

### About

Internet-in-a-Box brings the [Internet's crown jewels](https://internet-in-a-box.org/#quality-content) and the very best of the World’s Free Knowledge (Wikipedia, Khan Academy, OpenStreetMap, E-Books, etc) to those who are burning for learning — but just happen to be offline.

Use <b>drag-and-drop</b> to customize this "learning hotspot" with local gems too — tailored to the needs of your school, your library, your prison, your region and/or your very own family!

**_Why not build your own [LIBRARY OF ALEXANDRIA](https://internet-in-a-box.org/) with a $35 Raspberry Pi 4 computer, starting today?_**

### Known Issues

- Munin might not start (until reboot?) during IIAB installs on recent OS's like Ubuntu 23.04 and Debian 12: [#3434](https://github.com/iiab/iiab/issues/3434)
- JupyterHub and Calibre-Web require wheels / cryptography (and Rust >=1.48.0) which are currently missing from 32-bit Raspberry Pi OS, as of 2022-11-10: [PR #3421](https://github.com/iiab/iiab/pull/3421) [PR #3422](https://github.com/iiab/iiab/pull/3422) [PR #3459](https://github.com/iiab/iiab/pull/3459) [#3479](https://github.com/iiab/iiab/issues/3479)
- The [sudo iiab-network](https://github.com/iiab/iiab/tree/master/roles/network#readme) command doesn't cleanly recognize Wi-Fi routers (or Access Points) that you attach to IIAB with an Ethernet cable, with recent OS's like [Ubuntu 22.04](https://github.com/iiab/iiab/wiki/IIAB-Platforms).  Manual workarounds can help: [#3330](https://github.com/iiab/iiab/issues/3330) [#3385 (comment)](https://github.com/iiab/iiab/issues/3385#issuecomment-1263791330)
- Lokole (rural/offline email) may need to be installed "twice" as explained at: [#2833 (comment)](https://github.com/iiab/iiab/issues/2833#issuecomment-931559600).  Lokole's requirements.txt file needs to be updated upstream ([ascoderu/lokole#585](https://github.com/ascoderu/lokole/issues/585)), so in the meantime IIAB has implemented a temporary workaround patch ([PR #3149](https://github.com/iiab/iiab/pull/3149)).  See also: [PR ascoderu/lokole#593](https://github.com/ascoderu/lokole/pull/593) [PR #3276](https://github.com/iiab/iiab/pull/3276)
- A few residual issues may remain at: https://github.com/iiab/iiab/milestone/9