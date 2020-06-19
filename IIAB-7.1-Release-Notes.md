<!--TBA: Expected in Q2 2020.>

<!--For now, please see the [IIAB 7.0 Release Notes](https://github.com/iiab/iiab/wiki/IIAB-7.0-Release-Notes).-->

[Internet-in-a-Box](http://internet-in-a-box.org/) (IIAB) 7.1 was released June 6, 2020 (announcement forthcoming!)<!-- ([announcement](https://groups.google.com/forum/m/#!topic/unleashkids/Xe0eBQ4GFso)).-->

Use it to "steal" the [Internet's crown jewels](http://internet-in-a-box.org/#quality-content) and craft your own LIBRARY OF ALEXANDRIA with a $35 Raspberry Pi computer, or an old laptop.

Install Internet-in-a-Box (IIAB) 7.1 using its [1-line installer](http://download.iiab.io/7.1) to transform an old PC/laptop into a "learning palace" for a developing world school, that urgently needs this today!  Learn how easy it is to DIY an amazing digital library for any school, clinic or community on this planet:

**Drag-and-drop** the very best of the World's Free Knowledge (Wikipedia in any language, thousands of Khan Academy videos, zoomable OpenStreetMap, E-Books, WordPress journaling, the new Sugarizer 1.3, Toys from Trash electronics projects, RACHEL Content Packs, Kolibri, Nextcloud, ETC) for those who are burning for learning — but just happen to be offline.

In addition, our [new DIY videos](http://iiab.net/videos/) help less-connected communities get up to speed with technology essentials, to craft their very own IIAB community library.<!-- Our [YouTube videos](http://wiki.laptop.org/go/IIAB/FAQ#What_technical_documentation_exists.3F) help you customize your Internet-in-a-Box "learning hotspot" — for your school, your clinic, your library, your entire region — or your very own family.-->

_The crown jewels are all free, liberated — and open source too!  Internet-in-a-Box is now used in schools, libraries and medical clinics in more than 20 countries.  Why not DIY your own LIBRARY OF ALEXANDRIA with a $35 Raspberry Pi computer, starting today?_

<!--### _DRAFT_

[Internet-in-a-Box (IIAB)](http://internet-in-a-box.org) version 7.1 will build upon [IIAB 7.0](https://github.com/iiab/iiab/wiki/IIAB-7.0-Release-Notes), to be released June 6, 2020 ([Roadmap Ideas](https://github.com/iiab/iiab/wiki/IIAB-7.0-Release-Notes#what-might-future-versions-bring), [GitHub Milestone](https://github.com/iiab/iiab/milestone/6), [Wiki](http://wiki.laptop.org/go/IIAB/7.1)) in service of DIY digital libraries for schools, clinics and communities across all corners of the planet.

See our Frequently Asked Questions ([FAQ.IIAB.IO](http://wiki.laptop.org/go/IIAB/FAQ)) and consider installing Internet-in-a-Box today:

<p align="center">
  <b>curl <a href=http://download.iiab.io/7.1/install.txt>download.iiab.io/7.1/install.txt</a> | sudo bash</b>
</p>

Please [join us in making this major release happen](http://internet-in-a-box.org/pages/contributing.html), Thank You!

### About

Internet-in-a-Box brings the [Internet's crown jewels](http://internet-in-a-box.org/#quality-content) and the very best of the World’s Free Knowledge (Wikipedia, Khan Academy, OpenStreetMap, E-Books, etc) to those who are burning for learning — but just happen to be offline.

Use <b>drag-and-drop</b> to customize this "learning hotspot" with local gems too — tailored to the needs of your school, your library, your prison, your region and/or your very own family!

Why not build your own [LIBRARY OF ALEXANDRIA](https://www.youtube.com/channel/UC0cBGCxr_WPBPa3IqPVEe3g) with a $35 Raspberry Pi 4 computer, starting today?-->

### What's New?

- Operate your Internet-in-a-Box's internal Wi-Fi (1) as a learning hotspot _at the very same time that_ (2) its internal Wi-Fi is _also_ connected to an upstream Internet access point.  So you can update your IIAB while it's in use &mdash; or monitor ethical analytics.  <sub><sub>[PR #2393](https://github.com/iiab/iiab/pull/2393)</sub></sub>
  - Set the SSID and password of the Wi-Fi providing Internet access using (a) IIAB's Admin Console (http://box.lan/admin > Control > WiFi Control > Internet Access Wifi Router Details) or (b) follow [command-line instructions](https://github.com/iiab/iiab/wiki/IIAB-Platforms#operating-systems).
  - If you prefer to disable the dual nature of your IIAB's internal Wi-Fi, you can restore the older behavior by setting `wifi_up_down: False` in [/etc/iiab/local_vars.yml](http://wiki.laptop.org/go/IIAB/FAQ#What_is_local_vars.yml_and_how_do_I_customize_it.3F) (then use commands `iiab-hotspot-on` and `iiab-hotspot-off` as necessary, to toggle it back and forth).
- [Python 3.x](https://python-release-cycle.glitch.me/) instead of [Python 2.7](https://pythonclock.org/), puts Internet-in-a-Box (IIAB) on a whole new foundation for a new decade.  <sub><sub>[#1810](https://github.com/iiab/iiab/issues/1810)</sub></sub>
- [NGINX](https://github.com/iiab/iiab/blob/master/roles/nginx/README.md) alongside Apache (Apache is installed only as necessary) greatly modernizes IIAB's web server engine and associated infrastructure.  <sub><sub>[#224](https://github.com/iiab/iiab/issues/224)</sub></sub>
- Choose either OS on Raspberry Pi ([32-bit Raspberry Pi OS or 64-bit Ubuntu 20.04 LTS](https://github.com/iiab/iiab/wiki/IIAB-Platforms#operating-systems)).  While more experimental on Raspberry Pi hardware, some prefer Ubuntu for its (1) recent kernel in support of Raspberry Pi hardware, and (2) potential for 24-to-32 simultaneous WiFi connections, instead of just 18 with Raspberry Pi OS.  <sub><sub>[#823](https://github.com/iiab/iiab/issues/823)</sub></sub>
- [Captive Portal](http://wiki.laptop.org/go/IIAB/FAQ#Captive_Portal_Administration:_What_tips_.26_tricks_exist.3F) now works well on substantially more client devices and browsers.  <sub><sub>[PR #2185](https://github.com/iiab/iiab/pull/2185)</sub></sub>
- Instantly submit Content Pack descriptions/logos from your IIAB home page, so non-technical implementers/educators around the planet can rapidly & efficiently circulate ["menu item definitions"](https://github.com/iiab/iiab/wiki/IIAB-Menuing) &mdash; putting community action into high gear.  <sub><sub>[#1831](https://github.com/iiab/iiab/issues/1831)</sub></sub>
- Self-Clone your entire Internet-in-a-Box (IIAB) e.g. to an external microSD card, using IIAB's Admin Console: http://box.lan/admin > Install Content > Clone IIAB ([instructions](https://github.com/iiab/iiab-admin-console/blob/master/roles/console/files/help/InstContent.rst#clone-iiab-server), [FAQ](http://wiki.laptop.org/go/IIAB/FAQ#How_do_I_back_up.2C_shrink_.26_copy_IIAB_microSD_cards.3F)).  <sub><sub>[#2268](https://github.com/iiab/iiab/issues/2268)</sub></sub>
- Auto-validation of the most important variables in your [/etc/iiab/local_vars.yml](http://wiki.laptop.org/go/IIAB/FAQ#What_is_local_vars.yml_and_how_do_I_customize_it.3F) configuration file, now catches simple mistakes or typos automatically, alerting you from the get-go.  <sub><sub>[PR #2180](https://github.com/iiab/iiab/pull/2180)</sub></sub>
<!-- - Coming Soon: [Cham](https://github.com/eka-foundation/cham) is a lightweight live video streaming platform with adaptive bitrates for IIAB.  <sub><sub>[PR #1743](https://github.com/iiab/iiab/pull/1743)</sub></sub> -->

### What's Upgraded?

- [Kolibri 0.13.3+](https://medium.com/kolibri-releases/kolibri-v0-13-is-here-4ac99259367a) ([changelog](https://github.com/learningequality/kolibri/releases)) with URL _box/kolibri_
- [Nextcloud 19.0.0+](https://nextcloud.com/blog/) ([changelog](https://nextcloud.com/changelog/#latest19)) with URL _box/nextcloud_
- [Calibre-Web 0.6.8](https://github.com/janeczku/calibre-web#about) ([changelog](https://github.com/janeczku/calibre-web/releases)) with customizable URL's _box/books, box/libros, box/livres_
- [Calibre](https://calibre-ebook.com/whats-new) (4.12+ on Ubuntu and 3.39.1+ on Raspberry Pi OS/Debian) with URL _box:8080_
- [Lokole 0.6.8+](https://github.com/iiab/iiab/tree/master/roles/lokole#lokole-readme) ([changelog](https://github.com/ascoderu/lokole/releases)) email for rural communities, students and teachers, with URL _box/lokole_
- [Moodle 3.8.3+](https://docs.moodle.org/dev/Moodle_3.8.3_release_notes) based on [3.8](https://docs.moodle.org/dev/Moodle_3.8_release_notes) (see "Known Issues" below) with URL _box/moodle_
- [WordPress 5.4.1+](https://wordpress.org/support/wordpress-version/version-5-4-1/) based on [5.4](https://wordpress.org/news/2020/03/adderley/), with URL _box/wordpress_
- [Kiwix 3.1.1-4](https://en.wikipedia.org/wiki/Kiwix) ([changelog](https://github.com/kiwix/kiwix-tools/blob/master/Changelog)) with URL _box/kiwix_
- [Minetest 5.1.1 Server](https://www.minetest.net/) ([changelog](https://dev.minetest.net/Changelog#5.1.0_.E2.86.92_5.1.1)). Allows client machines with the 5.x Minetest app to run this Minecraft-like collaborative game in a shared virtual environment.
- [Sugarizer 1.3.0](https://groups.google.com/forum/m/#!topic/unleashkids/8vgGJ_LG_CA) ([changelog](https://github.com/llaske/sugarizer/blob/master/CHANGELOG.md#130---2020-03-27)) using [Sugarizer Server 1.2.0](https://github.com/llaske/sugarizer-server/) ([changelog](https://github.com/llaske/sugarizer-server/blob/master/CHANGELOG.md#120---2019-12-01)) with URL _box/sugarizer_
- [MediaWiki 1.34.1](https://mediawiki.org/wiki/Release_notes/1.34) ([changelog](https://www.mediawiki.org/wiki/Release_notes/1.34#MediaWiki_1.34.1)) with URL _box/mediawiki_
- [Node-RED 1.0.6+](https://nodered.org/blog/2019/09/30/version-1-0-released) ([changelog](https://github.com/node-red/node-red/blob/master/CHANGELOG.md), [docs](https://nodered.org/docs/)) with URL _box/nodered_
- [Gitea 1.11.6](https://github.com/iiab/iiab/tree/master/roles/gitea#gitea-readme) ([changelog](https://github.com/go-gitea/gitea/releases)) lightweight self-hosted "GitHub" version control system, to learn to code collaboratively, with URL _box/gitea_
- [phpMyAdmin 5.0.2](https://www.phpmyadmin.net/) ([changelog](https://github.com/phpmyadmin/phpmyadmin/releases)) for remote administration of MySQL
- [Node.js 12 LTS](https://medium.com/@nodejs/introducing-node-js-12-76c41a1b3f3f) ([changelog](https://nodejs.org/en/blog/release/))  <sub><sub>[PR #2075](https://github.com/iiab/iiab/pull/2075)</sub></sub>
- USB sticks/drives ([containing teacher content, "instantly" displayed at http://box/usb](http://faq.iiab.io/#Can_teachers_display_their_own_content.3F)) can now be removed cleanly and reliably  <sub><sub>[#2277](https://github.com/iiab/iiab/issues/2277)</sub></sub>
- [iiab-diagnostics](https://github.com/iiab/iiab/blob/master/scripts/iiab-diagnostics.README.md) now uses dpaste.com so [volunteers](http://internet-in-a-box.org/pages/contributing.html) can help you with remote IT support, redacting your passwords to protect your community's security  <sub><sub>[PR #2339](https://github.com/iiab/iiab/pull/2339)</sub></sub>
- [WikiHow](https://wikihow.com/) is now searchable in Spanish  <sub><sub>[PR #2349](https://github.com/iiab/iiab/pull/2349)</sub></sub>

### What might future versions bring?

- IIAB out-of-box guided discovery:
  - Better support for [Raspberry Pi Imager](https://www.raspberrypi.org/blog/raspberry-pi-imager-imaging-utility/) for effortless installs of prefab IIAB images  <sub><sub>[#2338](https://github.com/iiab/iiab/issues/2338)</sub></sub>
  - Automatic installation of "Content Bouquets" during IIAB installation (up to 64 GB or 128 GB typically) so new implementers can pick a language &mdash; _then hit the ground running._  <sub><sub>[#1958](https://github.com/iiab/iiab/issues/1958)</sub></sub>
  - Enhanced [HOW-TO Videos](http://iiab.net/videos/) ([old view](http://iiab.net/info/videos/)) for enterprising implementers, teachers and students, with actionable subtitles in common languages.  Building upon [IIAB's YouTube channel](https://www.youtube.com/channel/UC0cBGCxr_WPBPa3IqPVEe3g).  <sub><sub>[#1975](https://github.com/iiab/iiab/issues/1975)</sub></sub>
  - Out-of-box experience/guidance on our most popular OS (Raspberry Pi OS With Desktop) ?  <sub><sub>[#1979](https://github.com/iiab/iiab/issues/1979)</sub></sub>
- Restructuring of OSM (OpenStreetMap) <sub><sub>[#877](https://github.com/iiab/iiab/issues/877), [#1726](https://github.com/iiab/iiab/issues/1726) and [similar](https://github.com/iiab/iiab/search?q=OSM&type=Issues)</sub></sub>
  - Custom maps based on [Wikidata](https://en.wikipedia.org/wiki/Wikidata)? (Swapnil Sinha's [GSoC](https://www.mediawiki.org/wiki/Google_Summer_of_Code/2020) [project](https://phabricator.wikimedia.org/T248800))
  - [Magrit 0.8.11](http://magrit.cnrs.fr/) for civic/local mapmaking, with URL _box/magrit_ ? <sub><sub>[PR #1579](https://github.com/iiab/iiab/pull/1579)</sub></sub>
- Local Search Engine across most/all IIAB Content  <sub><sub>[#2429](https://github.com/iiab/iiab/issues/2429)</sub></sub>
- Lokole (community email) opportunities for tighter integration  <sub><sub>[#2445](https://github.com/iiab/iiab/issues/2445)</sub></sub>
- [Matomo](https://matomo.org/) for usage analytics, alongside some careful re-thinking of how IIAB teachers and content contributors can learn from users' needs.  <sub><sub>[#1762](https://github.com/iiab/iiab/issues/1762)</sub></sub>
- For a more detailed list, see the [Internet-in-a-Box (IIAB) 7.2 Milestone](https://github.com/iiab/iiab/milestone/7).

### Credits

Thank you e-v-e-r-y-o-n-e for building your own DIY Library of Alexandria.  To serve One & All.

Building on this software and designs contributed by Shanti Bhardwa, Nzolantima Swasisa, Mir Rodríguez Lombardo, Mitra Ardron, Kurt Maier, T.K. Kang, Eric Nitschke, César López-Natarén, Joshua Kanani, Josh Dennis, Arky R., Matt Johnson, James Heilman, Sam Zidovetzki, Reno McKenzie, Anish Mangal, Mikko Kotila, Avni Khatri, Blondel Mondésir, Evelyn Fitzgerald, George Hunt, Tim Moody, Jerry Vonau, Adam Holt — among many other contributors !

_Not just in your own community &mdash; but by keeping in touch with our [global volunteer community network](http://internet-in-a-box.org/pages/contributing.html) ([http://OFF.NETWORK](http://OFF.NETWORK)) each of you are providing the lifeblood "fieldback" &mdash; that keeps us motivated enabling Internet-in-a-Box's quality content collaborations across ALL communities!_

<!--[[Many Contributors TBA](http://internet-in-a-box.org/pages/contributing.html)]-->

Join our Thursday calls if you too can help: [MINUTES.IIAB.IO](http://MINUTES.IIAB.IO)

Frequently Asked Questions: [FAQ.IIAB.IO](http://FAQ.IIAB.IO)

### Known Issues

<!-- - Logging in to Kolibri and Nextcloud can fail (or worse, causing the login page to loop rapidly) if you've recently logged into IIAB's Admin Console.  A workaround is to open your browser in incognito/privacy mode.  <sub><sub>[#1532](https://github.com/iiab/iiab/issues/1532)</sub></sub> <sub><sub>[#2366](https://github.com/iiab/iiab/issues/2366)</sub></sub>-->
- If you enable [Captive Portal](http://wiki.laptop.org/go/IIAB/FAQ#Captive_Portal_Administration:_What_tips_.26_tricks_exist.3F), it can be painfully confusing with certain client OS's, e.g. Android 10.
- Moodle (3.8.x) is not working with IIAB.  While `apt install libapache2-mod-phpX.Y` might help (where X.Y is your actual php version) please consider Moodle 3.9+ LTS instead, by installing a [pre-release of IIAB 7.2](http://download.iiab.io).  <sub><sub>[PR #2447](https://github.com/iiab/iiab/pull/2447)</sub></sub>
- Sugarizer generally requires MongoDB, which is no longer packaged by Linux OS's like Debian 10 Buster.  <sub><sub>[#1437](https://github.com/iiab/iiab/issues/1437)</sub></sub>
- Node.js applications like Asterisk/FreePBX, Node-RED and Sugarizer won't work on Raspberry Pi Zero W (ARMv6) if you installed Node.js while on RPi 3, 3 B+ (ARMv7) or RPi 4 (ARMv8).  If necessary, run `apt remove nodejs` or `apt purge nodejs` then `rm /etc/apt/sources.list.d/nodesource.list; apt update` then ([attempt!](https://nodered.org/docs/hardware/raspberrypi#swapping-sd-cards)) to [install Node.js](https://github.com/iiab/iiab/blob/master/roles/nodejs/tasks/main.yml) _on the Raspberry Pi Zero W itself_ (a better approach than "cd /opt/iiab/iiab; ./runrole nodejs" is to try `apt install nodejs` or try installing the tar file mentioned at [#2082](https://github.com/iiab/iiab/issues/2082#issuecomment-569344617)).  You might also need `apt install npm`.  Whatever versions of Node.js and npm you install, make sure `/etc/iiab/iiab_state.yml` contains the line `nodejs_installed: True` (add it if nec!)  Finally, proceed to install Asterisk/FreePBX, Node-RED and/or Sugarizer.  <sub><sub>[#1799](https://github.com/iiab/iiab/issues/1799)</sub></sub>
- A few residual issues remain at: https://github.com/iiab/iiab/milestone/6