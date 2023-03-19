<!--TBA: Expected in ?? 2022.

For now, please see the [IIAB 7.2 Release Notes](https://github.com/iiab/iiab/wiki/IIAB-7.2-Release-Notes).-->

### _DRAFT_

[Internet-in-a-Box (IIAB)](https://internet-in-a-box.org) 8.1 preview releases are thoroughly tested, and can be installed today.

This builds on [IIAB 8.0](https://github.com/iiab/iiab/wiki/IIAB-8.0-Release-Notes), for DIY digital libraries in schools, clinics and communities across all corners of the planet.

IIAB 8.1's final release is expected later in 2023 ([Roadmap Ideas](https://github.com/iiab/iiab/wiki/IIAB-8.0-Release-Notes#what-might-future-versions-bring), [GitHub Milestone](https://github.com/iiab/iiab/milestone/9)).  See our Frequently Asked Questions ([FAQ.IIAB.IO](https://wiki.iiab.io/go/FAQ)) and consider installing a pre-release today:

# &nbsp; 🍓 <a href=https://download.iiab.io>download.iiab.io</a> 🍓

Do you have great ideas for [helpful Internet-in-a-Box videos?](https://www.youtube.com/channel/UC0cBGCxr_WPBPa3IqPVEe3g)

Please do connect with your suggestions, and [join us in making this major release happen!](https://internet-in-a-box.org/contributing.html)

### About

Internet-in-a-Box brings the [Internet's crown jewels](https://internet-in-a-box.org/#quality-content) and the very best of the World’s Free Knowledge (Wikipedia, Khan Academy, OpenStreetMap, E-Books, etc) to those who are burning for learning — but just happen to be offline.

Use <b>drag-and-drop</b> to customize this "learning hotspot" with local gems too — tailored to the needs of your school, your library, your prison, your region and/or your very own family!

**_Why not build your own [LIBRARY OF ALEXANDRIA](https://internet-in-a-box.org/) with a $35 Raspberry Pi 4 computer, starting today?_**

### What's Upgraded?

- [Calibre-Web 0.6.19+](https://github.com/janeczku/calibre-web#about) ([changelog](https://github.com/janeczku/calibre-web/releases), [
docs](https://github.com/iiab/iiab/tree/master/roles/calibre-web#readme)) with customizable URL's _box/books, box/libros, box/livres_
- [Kiwix 3.4.0](https://en.wikipedia.org/wiki/Kiwix) ([changelog](https://github.com/kiwix/kiwix-tools/blob/master/Changelog)), based on libzim 8.1.0 ([changelog](https://github.com/openzim/libzim/blob/master/ChangeLog)) and libkiwix 12.0.0 ([changelog](https://github.com/kiwix/libkiwix/blob/master/ChangeLog)), with URL _box/kiwix_  <sub><sub>[PR #3391](https://github.com/iiab/iiab/pull/3391)</sub></sub>
- [Kolibri 0.15.12+](https://github.com/learningequality/kolibri/releases/) adds Haitian Creole (Kreyòl ayisyen) and fixes peer importing of channels from "Local network or internet"  ([changelog](https://github.com/learningequality/kolibri/releases), [blog](https://blog.learningequality.org/)).  IIAB now installs Kolibri with the PPA method, making it [easy to upgrade](https://kolibri.readthedocs.io/en/latest/install/ubuntu-debian.html#id2) using `apt update` etc.  Use Kolibri with URL _box/kolibri_  <sub><sub>[#3227](https://github.com/iiab/iiab/issues/3227)</sub></sub> <sub><sub>[PR #3327](https://github.com/iiab/iiab/pull/3327)</sub></sub> <sub><sub>[PR #3490](https://github.com/iiab/iiab/pull/3490)</sub></sub>
- [MediaWiki 1.39.2 LTS](https://mediawiki.org/wiki/MediaWiki_1.39) <!--https://www.mediawiki.org/wiki/Release_notes/1.38--> ([changelog](https://phabricator.wikimedia.org/source/mediawiki/browse/REL1_39/RELEASE-NOTES-1.39)), with URL _box/wiki_  <sub><sub>[PR #3480](https://github.com/iiab/iiab/pull/3480)</sub></sub>
- [Moodle 4.1.1+ LTS](https://moodle.com/news/announcing-moodle-lms-4-1/) ([announcement](https://moodle.org/mod/forum/discuss.php?d=441029#p1774448), <!-- https://docs.moodle.org/dev/Moodle_4.1_release_notes --> [release notes / changelog](https://moodledev.io/general/releases/4.1/), [docs](https://docs.moodle.org/)) with URL _box/moodle_  (NOTE that IIAB attempts to install the [latest weekly pre-release](https://download.moodle.org/releases/development/) of [Moodle 4.2](https://moodle.org/mod/forum/) _if_ a bleeding-edge OS with PHP >= 8.3 is detected.)  <sub><sub>[PR #3470](https://github.com/iiab/iiab/pull/3470)</sub></sub>
- [Nextcloud 26.0.0+](https://nextcloud.com/blog/) ETA [2023-03-21](https://github.com/nextcloud/server/wiki/Maintenance-and-Release-Schedule#nextcloud-26) should work with PHP 8.2 (?) ([changelog](https://nextcloud.com/changelog/#latest26), [schedule](https://github.com/nextcloud/server/wiki/Maintenance-and-Release-Schedule)) with URL _box/nextcloud_  <sub><sub>[PR #3208](https://github.com/iiab/iiab/pull/3208)</sub></sub>
- [WordPress 6.2+](https://wordpress.org/news/) ETA [2023-03-28](https://make.wordpress.org/core/6-2/) ([6.2 field guide](https://make.wordpress.org/core/2023/03/09/wordpress-6-2-field-guide/), [6.1 field guide](https://make.wordpress.org/core/2022/10/12/wordpress-6-1-field-guide/), [6.0 field guide](https://make.wordpress.org/core/2022/05/03/wordpress-6-0-field-guide/), [5.9 field guide](https://make.wordpress.org/core/2022/01/10/wordpress-5-9-field-guide/), [5.8 field guide](https://make.wordpress.org/core/2021/07/03/wordpress-5-8-field-guide/), [5.7 field guide](https://make.wordpress.org/core/2021/02/23/wordpress-5-7-field-guide/), [5.6 field guide](https://make.wordpress.org/core/2020/11/20/wordpress-5-6-field-guide/)) with URL _box/wordpress_  <sub><sub>[PR #3210](https://github.com/iiab/iiab/pull/3210)</sub></sub>
- [Matomo 4.13.3+](https://github.com/iiab/iiab/tree/master/roles/matomo#readme) ([changelog](https://matomo.org/changelog/)) is like Google Analytics, but emphasizes privacy and data ownership, with URL _box/matomo_  <sub><sub>[PR #3460](https://github.com/iiab/iiab/pull/3460)</sub></sub>
- [JupyterHub 3.1.1+](https://github.com/iiab/iiab/tree/master/roles/jupyterhub#readme) ([changelog](https://jupyterhub.readthedocs.io/en/stable/changelog.html)) e.g. for data science students, with URL _box/jupyterhub_  <sub><sub>[PR #3476](https://github.com/iiab/iiab/pull/3476)</sub></sub>
- [Sugarizer 1.6.0](https://groups.google.com/g/unleashkids/c/G0IEe5DIPHw) ([changelog](https://github.com/llaske/sugarizer/blob/master/CHANGELOG.md#160---2022-01-04)) using [Sugarizer Server 1.5.0](https://github.com/llaske/sugarizer-server/) ([changelog](https://github.com/llaske/sugarizer-server/blob/master/CHANGELOG.md#140---2021-11-21)) with URL _box/sugarizer_  (using MongoDB 5.0 on 64-bit ARM, and MongoDB 6.0 on x86_64) <!-- https://www.mongodb.com/collateral/mongodb-5-whats-new -->  <sub><sub>[PR #3478](https://github.com/iiab/iiab/pull/3478)</sub></sub> <sub><sub>[PR #3483](https://github.com/iiab/iiab/pull/3483)</sub></sub>
- [Minetest 5.3.0+](https://github.com/iiab/iiab/tree/master/roles/minetest#readme) is like Minecraft, but open source!  <sub><sub>[PR #3426](https://github.com/iiab/iiab/pull/3426)</sub></sub>
- [Node-RED 3.0.2+](https://nodered.org/blog/2022/07/14/version-3-0-released) ([changelog](https://github.com/node-red/node-red/blob/master/CHANGELOG.md), [docs](https://nodered.org/docs/)) with URL _box/nodered_  <sub><sub>[PR #3248](https://github.com/iiab/iiab/pull/3248)</sub></sub>
- [AzuraCast 0.17.7+](https://github.com/iiab/iiab/tree/master/roles/azuracast#readme) ([changelog](https://github.com/AzuraCast/AzuraCast/blob/main/CHANGELOG.md), [releases](https://github.com/AzuraCast/AzuraCast/releases/), [docs](https://docs.azuracast.com/)) for radio-style MP3 streaming, with URL _box:12080_  <sub><sub>[PR #2946](https://github.com/iiab/iiab/pull/2946)</sub></sub> <sub><sub>[PR #3384](https://github.com/iiab/iiab/pull/3384)</sub></sub>
- [Gitea 1.19.0+](https://github.com/iiab/iiab/tree/master/roles/gitea#gitea-readme) ETA by/around Q2 2023 ([changelog](https://github.com/go-gitea/gitea/releases), [blog](https://blog.gitea.io/)), lightweight self-hosted "GitHub" version control system, to learn to code collaboratively, with URL _box/gitea_  <sub><sub>[PR #3451](https://github.com/iiab/iiab/pull/3451)</sub></sub>
- [Asterisk 19](https://www.sangoma.com/press-releases/sangoma-announces-asterisk-19-and-freepbx-16/) and [FreePBX 16](https://www.freepbx.org/freepbx-16-is-now-released-for-general-availability/) telephony server ([IIAB doc](https://github.com/iiab/iiab/tree/master/roles/pbx#readme)) with URL _box/freepbx_ (NGINX) or _box:83/freepbox_ (Apache) <sub><sub>[#3229](https://github.com/iiab/iiab/issues/3229)</sub></sub>
- [Lokole 0.8.2](https://github.com/ascoderu/lokole/releases) for rural/community email, with URL _box/lokole_  <sub><sub>[PR ascoderu/lokole#593](https://github.com/ascoderu/lokole/pull/593)</sub></sub>  <sub><sub>[PR #3276](https://github.com/iiab/iiab/pull/3276)</sub></sub>
- [Transmission 4.0.1+](https://transmissionbt.com/) ([changelog](https://github.com/transmission/transmission/releases/)) overhauled BitTorrent infra for FAST content downloads, coming later in 2023!  <sub><sub>[#3473](https://github.com/iiab/iiab/issues/3473)</sub></sub>
- [Node.js 19](https://nodejs.org/en/blog/announcements/v19-release-announce/) ([changelog](https://nodejs.org/en/blog/)) <!-- https://nodejs.org/en/blog/release/ --> preliminary support, with Node.js 20 support coming [later in 2023](https://nodejs.dev/en/about/releases/)  <sub><sub>[PR #3466](https://github.com/iiab/iiab/pull/3466)</sub></sub>
- [PHP 8.2](https://www.php.net/releases/8.1/en.php) preliminary support, e.g. for 2023 OS's like Debian 12 Bookworm and Ubuntu 23.10  <sub><sub>[PR #3470](https://github.com/iiab/iiab/pull/3470)</sub></sub>
- [phpMyAdmin 5.2.1](https://www.phpmyadmin.net/news/) ([changelog](https://github.com/phpmyadmin/phpmyadmin/releases)) for remote administration of MySQL  <sub><sub>[PR #3474](https://github.com/iiab/iiab/pull/3474)
- [ansible-core 2.15](https://docs.ansible.com/ansible/devel/roadmap/ROADMAP_2_15.html) ETA 2023-05-15 ([changelog](https://github.com/ansible/ansible/blob/stable-2.14/changelogs/CHANGELOG-v2.14.rst#ansible-core-214-cmon-everybody-release-notes)) as implemented by [scripts/ansible](https://wiki.iiab.io/go/FAQ#What_is_Ansible_and_what_version_should_I_use%3F)  <sub><sub>[PR #3496](https://github.com/iiab/iiab/pull/3496)</sub></sub>

### Known Issues

- Munin might not start (until reboot?) during IIAB installs on recent OS's like Ubuntu 23.04 and Debian 12.  [#3434](https://github.com/iiab/iiab/issues/3434)
- Asterisk and FreePBX might not install on Raspberry Pi OS.  (And of course, they certainly cannot be installed on modern OS's with PHP 8; so using [Debian 11 with PHP 7.4 on x86_64](https://github.com/iiab/iiab/tree/master/roles/pbx#pbx-readme) is recommended for now!)  [#3489](https://github.com/iiab/iiab/issues/3489)
- The [sudo iiab-network](https://github.com/iiab/iiab/tree/master/roles/network#readme) command doesn't cleanly recognize Wi-Fi routers (or Access Points) that you attach to IIAB with an Ethernet cable, with recent OS's like [Ubuntu 22.04](https://github.com/iiab/iiab/wiki/IIAB-Platforms).  Manual workarounds can help: [#3330](https://github.com/iiab/iiab/issues/3330) [#3385 (comment)](https://github.com/iiab/iiab/issues/3385#issuecomment-1263791330)
- A few residual issues may remain at: https://github.com/iiab/iiab/milestone/9