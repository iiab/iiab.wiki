<!-- TBA: Expected in Q1 2021.

For now, please see the [IIAB 7.2 Release Notes](https://github.com/iiab/iiab/wiki/IIAB-7.2-Release-Notes).

### _DRAFT_ -->

[Internet-in-a-Box (IIAB)](https://internet-in-a-box.org) 8.0 was released December 31, 2022 ([changelog](https://github.com/iiab/iiab/releases/tag/release-8.0)).  <!-- building on [IIAB 7.2](https://github.com/iiab/iiab/wiki/IIAB-7.2-Release-Notes) ([changelog](https://github.com/iiab/iiab/releases/tag/release-8.0)) for DIY digital libraries in schools, clinics and communities across all corners of the planet. -->

Use it to "steal" the [Internet's crown jewels](https://internet-in-a-box.org/#quality-content) and craft your own LIBRARY OF ALEXANDRIA with a $35 Raspberry Pi computer, or an old laptop.

Install Internet-in-a-Box (IIAB) 8.0 using its [1-line installer](https://download.iiab.io/8.0/) to transform an old PC/laptop into a "learning palace" for a developing world school, that urgently needs this today!  Learn how easy it is to DIY (Frequently Asked Questions at [FAQ.IIAB.IO](https://wiki.iiab.io/go/FAQ)) an amazing digital library for any school, clinic or community on this planet:

# &nbsp; 🍓 <a href=https://download.iiab.io>download.iiab.io</a> 🍓

**Drag-and-drop** the very best of the World's Free Knowledge (Wikipedia in any language, thousands of Khan Academy videos, zoomable OpenStreetMap, E-Books, WordPress journaling, the new Sugarizer 1.5, Toys from Trash electronics projects, RACHEL Content Packs, Kolibri, Nextcloud, ETC) for those who are burning for learning — but just happen to be offline.

_The crown jewels are all free, liberated — and open source too!  Internet-in-a-Box is now used in schools, libraries and medical clinics in more than 20 countries.  Why not DIY your own LIBRARY OF ALEXANDRIA with a $35 Raspberry Pi computer, starting today?_

<!-- ### About

Internet-in-a-Box brings the [Internet's crown jewels](https://internet-in-a-box.org/#quality-content) and the very best of the World’s Free Knowledge (Wikipedia, Khan Academy, OpenStreetMap, E-Books, etc) to those who are burning for learning — but just happen to be offline.

Use <b>drag-and-drop</b> to customize this "Learning Hotspot" with local gems too — tailored to the needs of your school, your library, your prison, your region and/or your very own family!

**_Why not build your own [LIBRARY OF ALEXANDRIA](https://internet-in-a-box.org/) with a $35 Raspberry Pi 4 computer, starting today?_** -->

### What's New?

- Use the [64-bit OS Raspberry Pi OS](https://www.raspberrypi.com/news/raspberry-pi-os-64-bit/) ([Lite](https://downloads.raspberrypi.org/raspios_lite_arm64/images/) or [with desktop](https://downloads.raspberrypi.org/raspios_arm64/images/)) which benchmarks ["~48% faster"](https://www.phoronix.com/scan.php?page=article&item=raspberrypi-32bit-64bit&num=1) and allows schools to build up thoughtful e-book collections, e.g. if you run `sudo apt install calibre` (to install useful tools like [calibredb](https://manual.calibre-ebook.com/generated/en/calibredb.html) and [ebook-convert](https://manual.calibre-ebook.com/generated/en/ebook-convert.html)).
  - BONUS: Your 64-bit Internet-in-a-Box microSD card will work in $15 Zero 2 W computers (if you don't overstress its 512MB RAM!)
  - Or use the original [32-bit Raspberry Pi OS](https://www.raspberrypi.com/software/operating-systems/#raspberry-pi-os-32-bit), if you need your Internet-in-a-Box microSD card(s) to work in the older $10 Raspberry Pi Zero W.
- Support for [Ubuntu 22.04 LTS](https://releases.ubuntu.com/22.04/), [Ubuntu 22.10](https://releases.ubuntu.com/22.10/) and [Mint 21](https://itsfoss.com/linux-mint-21-features/).  <sub><sub>[PR #3189](https://github.com/iiab/iiab/pull/3189)</sub></sub> <sub><sub>[#3307](https://github.com/iiab/iiab/issues/3307)</sub></sub>
  - Preliminary support for [Debian 12 Bookworm](https://release.debian.org/bookworm/freeze_policy.html) and [Ubuntu 23.04](https://www.omgubuntu.co.uk/2022/11/download-ubuntu-23-04-daily-builds) pre-releases, if you read Section 2. of [IIAB Platforms](https://github.com/iiab/iiab/wiki/IIAB-Platforms).  <sub><sub>[#3399](https://github.com/iiab/iiab/issues/3399)</sub></sub>
  - Preliminary support for WSL 1.0.0 <sub><sub>[#3377](https://github.com/iiab/iiab/issues/3377)</sub></sub>
- [IIAB Maps](https://github.com/iiab/iiab/wiki/IIAB-Maps) for each continent/region are updated &mdash; and downloads are now dramatically faster!  You can also now [customize the highlighting](https://github.com/iiab/iiab/wiki/IIAB-Maps#customizations) of OpenStreetMap and Satellite Photo areas of interest.  <sub><sub>[#3077](https://github.com/iiab/iiab/issues/3077)</sub></sub>
- Install (or disable!) IIAB Apps a.k.a. services on-the-fly, using IIAB's Admin Console [Configure](https://github.com/iiab/iiab-admin-console/blob/master/roles/console/files/help/Config.rst) menu.  Then click `Save Configuration` followed by `Install Configured Options`.  <sub><sub>[PR iiab-admin-console#475](https://github.com/iiab/iiab-admin-console/pull/475)</sub></sub>
  - App install speed is faster!  <sub><sub>[PR #3272](https://github.com/iiab/iiab/pull/3272)</sub></sub>
  - Uses `skip_role_on_error: True` to help you install any large set IIAB Apps without interruption.  <sub><sub>[PR #3262](https://github.com/iiab/iiab/pull/3262)</sub></sub>
- Learning Hotspot configuration magic:
  - http://10.10.10.10 = http://box = http://box.lan by popular demand &mdash; super-easy to type into every smartphone/tablet/laptop browser!  <sub><sub>[PR #3299](https://github.com/iiab/iiab/pull/3299)</sub></sub>
  - How many student Wi-Fi connections do you want your Raspberry Pi's internal hotspot to offer?  You can now set `rpizerow_rpi3_wifi_firmware` and/or `rpi3bplus_rpi4_wifi_firmware` in your IIAB's [/etc/iiab/local_vars.yml](https://wiki.iiab.io/go/FAQ#What_is_local_vars.yml_and_how_do_I_customize_it%3F) depending on your scalability-versus-features needs.  <sub><sub>[PR #3103](https://github.com/iiab/iiab/pull/3103)</sub></sub>
  - [Hotspot (AP mode) capability detection](https://wiki.iiab.io/go/FAQ#Can_I_create_a_Wi-Fi_hotspot_using_an_old_laptop%3F), to help [upcycle](https://en.wikipedia.org/wiki/Upcycling) old laptops into brand new IIAB's!  <sub><sub>[PR #3222](https://github.com/iiab/iiab/pull/3222)</sub></sub>
  - Honor country code if already set by Raspberry Pi OS.  <sub><sub>[PR #3179](https://github.com/iiab/iiab/pull/3179)</sub></sub>
- [Matomo 4.13.0+](https://github.com/iiab/iiab/tree/master/roles/matomo#readme) ([changelog](https://matomo.org/changelog/)) is like Google Analytics, but emphasizes privacy and data ownership, with URL _box/matomo_  <sub><sub>[PR #3304](https://github.com/iiab/iiab/pull/3304)</sub></sub>
  - If you just want a quick statistical dashboard, also try [AWStats](https://awstats.sourceforge.io/), with URL _box/awstats_
- It's now super easy to [remotely support your IIAB](https://github.com/iiab/iiab/tree/master/roles/remoteit#readme) using https://remote.it — see also [“How can I remotely manage my Internet-in-a-Box?”](https://wiki.iiab.io/go/FAQ#How_can_I_remotely_manage_my_Internet-in-a-Box%3F)  <sub><sub>[PR #3161](https://github.com/iiab/iiab/pull/3161)</sub></sub>
- If you clone your IIAB onto a larger microSD, disk, SSD or USB stick, you can make use of the entire space on the new media (if you create a file named `/.expand-rootfs` and then reboot the new IIAB, which will auto-expand its root filesystem).  This also now works with external USB boot drives.  Raspberry Pi OS is supported, with other OS's possible later.  <sub><sub>[PR #3137](https://github.com/iiab/iiab/pull/3137)</sub></sub> <sub><sub>[#3325](https://github.com/iiab/iiab/issues/3325)</sub></sub> <sub><sub>[PR #3336](https://github.com/iiab/iiab/pull/3336)</sub></sub> <sub><sub>[PR #3337](https://github.com/iiab/iiab/pull/3337)</sub></sub> <sub><sub>[#3362](https://github.com/iiab/iiab/issues/3362)</sub></sub>
- Similar to the [iiab-diagnostics](https://github.com/iiab/iiab/blob/master/scripts/iiab-diagnostics.README.md#objective) command but far more concise: you can also now run [iiab-summary](https://github.com/iiab/iiab/blob/master/scripts/iiab-summary) to see a 20-25 line overview of your IIAB installation.  <sub><sub>[PR #3267](https://github.com/iiab/iiab/pull/3267)</sub></sub>

### What's Upgraded?

- [Calibre-Web 0.6.19+](https://github.com/janeczku/calibre-web#about) ([changelog](https://github.com/janeczku/calibre-web/releases), [
docs](https://github.com/iiab/iiab/tree/master/roles/calibre-web#readme)) with customizable URL's _box/books, box/libros, box/livres_
- [Kiwix 3.4.0](https://en.wikipedia.org/wiki/Kiwix) ([changelog](https://github.com/kiwix/kiwix-tools/blob/master/Changelog)), based on libzim 8.1.0 ([changelog](https://github.com/openzim/libzim/blob/master/ChangeLog)) and libkiwix 12.0.0 ([changelog](https://github.com/kiwix/libkiwix/blob/master/ChangeLog)), with URL _box/kiwix_  <sub><sub>[PR #3391](https://github.com/iiab/iiab/pull/3391)</sub></sub>
- [Kolibri 0.15.9+](https://github.com/learningequality/kolibri/releases/) fixes peer importing of channels from "Local network or internet"  ([changelog](https://github.com/learningequality/kolibri/releases), [blog](https://blog.learningequality.org/)).  And IIAB now installs Kolibri with the PPA method, making it [easy to upgrade](https://kolibri.readthedocs.io/en/latest/install/ubuntu-debian.html#id2) using `apt update` etc.  Use Kolibri with URL _box/kolibri_  <sub><sub>[#3227](https://github.com/iiab/iiab/issues/3227)</sub></sub> <sub><sub>[PR #3327](https://github.com/iiab/iiab/pull/3327)</sub></sub>
- [MediaWiki 1.39.0 LTS](https://mediawiki.org/wiki/MediaWiki_1.39) <!--https://www.mediawiki.org/wiki/Release_notes/1.38--> ([changelog](https://phabricator.wikimedia.org/source/mediawiki/browse/REL1_39/RELEASE-NOTES-1.39)), with URL _box/wiki_  <sub><sub>[PR #3431](https://github.com/iiab/iiab/pull/3431)</sub></sub>
- [Moodle 4.1 LTS](https://moodle.com/news/announcing-moodle-lms-4-1/) ([announcement](https://moodle.org/mod/forum/discuss.php?d=441029#p1774448), <!-- https://docs.moodle.org/dev/Moodle_4.1_release_notes --> [release notes / changelog](https://moodledev.io/general/releases/4.1/), [docs](https://docs.moodle.org/)) with URL _box/moodle_  (NOTE that IIAB attempts to install the [latest weekly pre-release](https://download.moodle.org/releases/development/) of [Moodle 4.2](https://moodle.org/mod/forum/) _if_ a bleeding-edge OS with PHP >= 8.2 is detected.)  <sub><sub>[PR #3430](https://github.com/iiab/iiab/pull/3430)</sub></sub>
- [Nextcloud 25.0.2+](https://nextcloud.com/blog/) ([changelog](https://nextcloud.com/changelog/#latest25), [schedule](https://github.com/nextcloud/server/wiki/Maintenance-and-Release-Schedule)) with URL _box/nextcloud_  <sub><sub>[PR #3208](https://github.com/iiab/iiab/pull/3208)</sub></sub>
- [WordPress 6.1.1+](https://wordpress.org/news/2022/11/misha/) ([6.1 field guide](https://make.wordpress.org/core/2022/10/12/wordpress-6-1-field-guide/), [6.0 field guide](https://make.wordpress.org/core/2022/05/03/wordpress-6-0-field-guide/), [5.9 field guide](https://make.wordpress.org/core/2022/01/10/wordpress-5-9-field-guide/), [5.8 field guide](https://make.wordpress.org/core/2021/07/03/wordpress-5-8-field-guide/), 
 [5.7 field guide](https://make.wordpress.org/core/2021/02/23/wordpress-5-7-field-guide/), [5.6 field guide](https://make.wordpress.org/core/2020/11/20/wordpress-5-6-field-guide/)) with URL _box/wordpress_  <sub><sub>[PR #3210](https://github.com/iiab/iiab/pull/3210)</sub></sub>
- [Sugarizer 1.6.0](https://groups.google.com/g/unleashkids/c/G0IEe5DIPHw) ([changelog](https://github.com/llaske/sugarizer/blob/master/CHANGELOG.md#160---2022-01-04)) using [Sugarizer Server 1.4.0](https://github.com/llaske/sugarizer-server/) ([changelog](https://github.com/llaske/sugarizer-server/blob/master/CHANGELOG.md#140---2021-11-21)) with URL _box/sugarizer_  (using MongoDB 3.0 or 4.4 for older CPU's, and optionally MongoDB 5.0/6.0 for modern CPU's) <!-- https://www.mongodb.com/collateral/mongodb-5-whats-new -->  <sub><sub>[PR #3099](https://github.com/iiab/iiab/pull/3099)</sub></sub> <sub><sub>[PR #3241](https://github.com/iiab/iiab/pull/3241)</sub></sub> <sub><sub>[PR #3380](https://github.com/iiab/iiab/pull/3380)</sub></sub>
- [Minetest 5.3.0+](https://github.com/iiab/iiab/tree/master/roles/minetest#readme) is like Minecraft, but open source!  <sub><sub>[PR #3426](https://github.com/iiab/iiab/pull/3426)</sub></sub>
- [Node-RED 3.0.2+](https://nodered.org/blog/2022/07/14/version-3-0-released) ([changelog](https://github.com/node-red/node-red/blob/master/CHANGELOG.md), [docs](https://nodered.org/docs/)) with URL _box/nodered_  <sub><sub>[PR #3248](https://github.com/iiab/iiab/pull/3248)</sub></sub>
- [AzuraCast 0.17.6+](https://github.com/iiab/iiab/tree/master/roles/azuracast#readme) ([changelog](https://github.com/AzuraCast/AzuraCast/blob/main/CHANGELOG.md), [releases](https://github.com/AzuraCast/AzuraCast/releases/), [docs](https://docs.azuracast.com/)) for radio-style MP3 streaming, with URL _box:12080_  <sub><sub>[PR #2946](https://github.com/iiab/iiab/pull/2946)</sub></sub> <sub><sub>[PR #3384](https://github.com/iiab/iiab/pull/3384)</sub></sub>
- [Gitea 1.18.0+](https://github.com/iiab/iiab/tree/master/roles/gitea#gitea-readme) ([changelog](https://github.com/go-gitea/gitea/releases), [blog](https://blog.gitea.io/)), lightweight self-hosted "GitHub" version control system, to learn to code collaboratively, with URL _box/gitea_  <sub><sub>[PR #3451](https://github.com/iiab/iiab/pull/3451)</sub></sub>
- [Asterisk 19](https://www.sangoma.com/press-releases/sangoma-announces-asterisk-19-and-freepbx-16/) and [FreePBX 16](https://www.freepbx.org/freepbx-16-is-now-released-for-general-availability/) telephony server ([IIAB doc](https://github.com/iiab/iiab/tree/master/roles/pbx#readme)) with URL _box/freepbx_ (NGINX) or _box:83/freepbox_ (Apache) <sub><sub>[PR #3229](https://github.com/iiab/iiab/issues/3229)</sub></sub>
- [Lokole 0.8.2](https://github.com/ascoderu/lokole/releases/tag/0.8.2) for rural/community email, with URL _box/lokole_  <sub><sub>[PR ascoderu/lokole#593](https://github.com/ascoderu/lokole/pull/593)</sub></sub>  <sub><sub>[PR #3276](https://github.com/iiab/iiab/pull/3276)</sub></sub>
- [Node.js 18](https://nodejs.org/en/blog/announcements/v18-release-announce/) ([changelog](https://nodejs.org/en/blog/)) <!-- https://nodejs.org/en/blog/release/ --> across all apps  <sub><sub>[PR #3186](https://github.com/iiab/iiab/pull/3186)</sub></sub>
- [PHP 8.1](https://www.php.net/releases/8.1/en.php) support, for OS's like Ubuntu 22.04, Ubuntu 22.10, Mint 21 and Debian 12  <sub><sub>[PR #2832](https://github.com/iiab/iiab/pull/2832)</sub></sub> <sub><sub>[PR #3382](https://github.com/iiab/iiab/pull/3382)</sub></sub>
- [phpMyAdmin 5.2.0](https://www.phpmyadmin.net/news/) ([changelog](https://github.com/phpmyadmin/phpmyadmin/releases)) for remote administration of MySQL  <sub><sub>[PR #3218](https://github.com/iiab/iiab/pull/3218)
- [ansible-core 2.14](https://github.com/ansible/ansible/blob/stable-2.14/changelogs/CHANGELOG-v2.14.rst#ansible-core-214-cmon-everybody-release-notes) as implemented by [scripts/ansible](https://wiki.iiab.io/go/FAQ#What_is_Ansible_and_what_version_should_I_use%3F)  <sub><sub>[PR #3432](https://github.com/iiab/iiab/pull/3432)
- "Power Off" button is properly concealed for schools that do not want disruption  <sub><sub>[#3109](https://github.com/iiab/iiab/issues/3109)</sub></sub>

### What might future versions bring?

- "Fieldback" Community Analytics
  - (1) Friendly for village librarians, (2) Actionable for IT implementers, (3) Thorough for education/medical researchers  <sub><sub>[#1268](https://github.com/iiab/iiab/issues/1268)</sub></sub>
  - Charts showing usage hourly/daily/weekly/monthly  <sub><sub>[PR #2511](https://github.com/iiab/iiab/pull/2511)</sub></sub>
  - [Matomo](https://matomo.org/) for usage analytics, alongside some careful re-thinking of how IIAB teachers and content contributors can learn from users' needs.  <sub><sub>[#1762](https://github.com/iiab/iiab/issues/1762)</sub></sub>
- IIAB out-of-box guided discovery
  - Automatic installation of "Learning Bouquets" during IIAB installation (up to 64 GB or 128 GB typically, "I want what she has!") so new implementers can pick a language &mdash; _then hit the ground running._  <sub><sub>[#1958](https://github.com/iiab/iiab/issues/1958)</sub></sub>
  - Updating & Versioning Infra for:
    1. Learning Bouquets, Content Packs, Kolibri Channels (and Student Portfolios?).  Peer catalogs, relating to torrenting/mirroring below?  <sub><sub>[#857](https://github.com/iiab/iiab/issues/857)</sub></sub> <sub><sub>[#2553](https://github.com/iiab/iiab/issues/2553)</sub></sub>
    2. IIAB Apps "Registry" (might coordinate with point releases?)  <sub><sub>[PR #2533](https://github.com/iiab/iiab/pull/2533)</sub></sub>
    3. IIAB software (effectively point releases like 7.2.1?)
  - Torrent-like content interchange between IIAB's ("Maps might be enough for starters...possibly also including Satellite Photos?") as the Sneakernet-of-Alexandria grows more real!  <sub><sub>[PR #2572](https://github.com/iiab/iiab/pull/2572)</sub></sub>  
  - Better support for [Raspberry Pi Imager](https://www.raspberrypi.org/blog/raspberry-pi-imager-imaging-utility/) for effortless installs of prefab IIAB images  <sub><sub>[#2338](https://github.com/iiab/iiab/issues/2338)</sub></sub>
  - Enhanced [HOW-TO Videos](http://iiab.net/videos/) ([old view](http://iiab.net/info/videos/)) for enterprising implementers, teachers and students, with actionable subtitles in common languages.  Building upon [IIAB's YouTube channel](https://www.youtube.com/channel/UC0cBGCxr_WPBPa3IqPVEe3g).  <sub><sub>[#1975](https://github.com/iiab/iiab/issues/1975)</sub></sub>
  - Out-of-box experience/guidance on our most popular OS (Raspberry Pi OS With Desktop) ?  <sub><sub>[#1979](https://github.com/iiab/iiab/issues/1979)</sub></sub>
- Local Search Engine across most/all IIAB Content  <sub><sub>[#2429](https://github.com/iiab/iiab/issues/2429)</sub></sub>
- For a more detailed list, see the [Internet-in-a-Box (IIAB) 8.1 Milestone](https://github.com/iiab/iiab/milestone/9)

### Credits

Thank you e-v-e-r-y-o-n-e for building your own DIY Library of Alexandria.  To serve One & All.

Building on this software and designs contributed by Mohamad Abu-ElHaggag, Carl Wivagg, Nzolantima Swasisa, Nathan Koops, Shanti Bhardwa, Mir Rodríguez Lombardo, Mitra Ardron, Kurt Maier, T.K. Kang, Eric Nitschke, César López-Natarén, Joshua Kanani, Josh Dennis, Arky R., Matt Johnson, James Heilman, Sam Zidovetzki, Reno McKenzie, Anish Mangal, Mikko Kotila, Avni Khatri, Blondel Mondésir, Evelyn Fitzgerald, Denis Lafontant, George Hunt, Tim Moody, Jerry Vonau, Adam Holt — among many other contributors !

_Not just in your own community &mdash; but by keeping in touch with our [global volunteer community network](https://internet-in-a-box.org/pages/contributing.html) ([http://OFF.NETWORK](http://OFF.NETWORK)) each of you are providing the lifeblood "fieldback" &mdash; that keeps us motivated enabling Internet-in-a-Box's quality content collaborations across ALL communities!_

<!--[[Many Contributors TBA](https://internet-in-a-box.org/pages/contributing.html)]-->

Join our Thursday calls if you too can help: [MINUTES.IIAB.IO](http://MINUTES.IIAB.IO)

Frequently Asked Questions: [FAQ.IIAB.IO](https://wiki.iiab.io/go/FAQ)

### Known Issues

- JupyterHub and Calibre-Web require wheels / cryptography (and Rust >=1.48.0) which are currently missing from 32-bit Raspberry Pi OS, as of 2022-11-10: [PR #3421](https://github.com/iiab/iiab/pull/3421) [PR #3422](https://github.com/iiab/iiab/pull/3422)
- The [sudo iiab-network](https://github.com/iiab/iiab/tree/master/roles/network#readme) command doesn't cleanly recognize Wi-Fi routers (or Access Points) that you attach to IIAB with an Ethernet cable, with recent OS's like [Ubuntu 22.04](https://github.com/iiab/iiab/wiki/IIAB-Platforms).  Manual workarounds can help: [#3330](https://github.com/iiab/iiab/issues/3330) [#3385 (comment)](https://github.com/iiab/iiab/issues/3385#issuecomment-1263791330)
- Lokole (rural/offline email) needs to be installed "twice" as explained at: [#2833 (comment)](https://github.com/iiab/iiab/issues/2833#issuecomment-931559600).  Lokole's requirements.txt file needs to be updated upstream ([ascoderu/lokole#585](https://github.com/ascoderu/lokole/issues/585)), so in the meantime IIAB has implemented a temporary workaround patch ([PR #3149](https://github.com/iiab/iiab/pull/3149)).  Progress is coming, likely in Q4 2022: [PR ascoderu/lokole#593](https://github.com/ascoderu/lokole/pull/593) [PR #3276](https://github.com/iiab/iiab/pull/3276)
- A few residual issues may remain at: https://github.com/iiab/iiab/milestone/8