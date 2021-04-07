<!--TBA: Expected in Q4 2020.

For now, please see the [IIAB 7.1 Release Notes](https://github.com/iiab/iiab/wiki/IIAB-7.1-Release-Notes).-->

### _DRAFT_

[Internet-in-a-Box (IIAB)](http://internet-in-a-box.org) version 7.2 will build upon [IIAB 7.1](https://github.com/iiab/iiab/wiki/IIAB-7.1-Release-Notes), and is expected in Q2 2021 ([Roadmap Ideas](https://github.com/iiab/iiab/wiki/IIAB-7.1-Release-Notes#what-might-future-versions-bring), [GitHub Milestone](https://github.com/iiab/iiab/milestone/7), [Wiki](http://wiki.laptop.org/go/IIAB/7.2)) in service of DIY digital libraries for schools, clinics and communities across all corners of the planet.

See our Frequently Asked Questions ([FAQ.IIAB.IO](http://wiki.laptop.org/go/IIAB/FAQ)) and consider installing a pre-release today:

<p align="center">
  <b><a href=http://download.iiab.io>download.iiab.io</a></b>
  <!--[download.iiab.io](http://download.iiab.io)-->
</p>

Please [join us in making this major release happen!](http://internet-in-a-box.org/pages/contributing.html)

### About

Internet-in-a-Box brings the [Internet's crown jewels](http://internet-in-a-box.org/#quality-content) and the very best of the World’s Free Knowledge (Wikipedia, Khan Academy, OpenStreetMap, E-Books, etc) to those who are burning for learning — but just happen to be offline.

Use <b>drag-and-drop</b> to craft your very own "learning hotspot" with local gems too — tailored to the needs of your school, your library, your prison, your region and/or your very own family!

**_Why not build your own [LIBRARY OF ALEXANDRIA](http://internet-in-a-box.org/) with a $35 Raspberry Pi 4 computer, starting today?_**

### What's New?

- Satellite Photos for any 100x100 km, 300x300 km, or 1000x1000 km region(s) of the world needed by your community!  <sub><sub>[PR iiab/maps#29](https://github.com/iiab/maps/pull/29)</sub></sub> <sub><sub>[iiab/iiab-admin-console#340](https://github.com/iiab/iiab-admin-console/issues/340)</sub></sub>
  - These include [14 levels of zoom](https://github.com/iiab/iiab/wiki/IIAB-Maps) — allowing you to see schools, city parks, sports fields and farm details.
  - 10 levels of zoom are also included, for the entire world — allowing you to see urban, industrial and ecological patterns at a high level — observing glaciers, lakes, forests, deserts, cities and agriculture.
  - IIAB Map Packs (for your favorite continent, based on OpenStreetMap) now download up to 100X faster.  <sub><sub>[PR iiab/maps#38](https://github.com/iiab/maps/pull/38)</sub></sub>
  - Students can _add map overlays, photos and descriptions_ for local points-of-interest.
  - Please see [What's New with IIAB Maps in IIAB 7.2?](https://github.com/iiab/iiab/blob/master/roles/osm-vector-maps/README.md#whats-new-with-iiab-maps-in-iiab-72) and look over a [sample screenshot of the "Install IIAB Maps" page](https://user-images.githubusercontent.com/2458907/94740848-46c4eb00-0341-11eb-93ea-e3e4758dce48.png).
- Connect 5X more WiFi client devices than Raspberry Pi OS (which limits you to 6 student WiFi devices on most recent Raspberry Pis, or 10 on older Raspberry Pis).  <sub><sub>[#823](https://github.com/iiab/iiab/issues/823#issuecomment-662285202)</sub></sub>
  - IIAB 7.2 increases this to [30-32 simultaneous students' WiFi devices](https://github.com/iiab/iiab/blob/master/roles/firmware/tasks/main.yml) — in support of full classrooms.
  - Use this so your student devices and teacher/librarian smartphones don't get locked out!
- Support for [Linux Mint 20](http://wiki.laptop.org/go/IIAB/FAQ#What_OS_should_I_use.3F), as requested in several developing world countries, for its friendlier graphical interface.  Thanks to IIAB's support for [Ubuntu 20.04](http://wiki.laptop.org/go/IIAB/FAQ#What_OS_should_I_use.3F) (on PC's and Raspberry Pi both!)  <sub><sub>[PR #2501](https://github.com/iiab/iiab/pull/2501)</sub></sub>
  - On PC's, IIAB can also run on [Debian 11 (Bullseye) pre-releases](http://wiki.laptop.org/go/IIAB/FAQ#What_OS_should_I_use.3F), or the older [Debian 10](http://wiki.laptop.org/go/IIAB/FAQ#What_OS_should_I_use.3F).  <sub><sub>[PR #2582](https://github.com/iiab/iiab/pull/2582)</sub></sub> <sub><sub>[#2658](https://github.com/iiab/iiab/issues/2658)</sub></sub>
  - On Raspberry Pi, your _safest bet_ is the [32-bit Raspberry Pi OS](http://wiki.laptop.org/go/IIAB/FAQ#What_OS_should_I_use.3F), that supports the new 5.10 LTS Linux kernel.  <sub><sub>[PR #2686](https://github.com/iiab/iiab/pull/2686)</sub></sub>
  - Also on Raspberry Pi, 64-bit OS's are starting to appear, though beware these are still very rough!  _At Your Own Risk,_ you can try out IIAB's experimental support for: [64-bit Raspberry Pi OS](http://wiki.laptop.org/go/IIAB/FAQ#What_OS_should_I_use.3F), [64-bit Ubuntu 20.10 (Groovy Gorilla)](http://wiki.laptop.org/go/IIAB/FAQ#What_OS_should_I_use.3F) and [64-bit Ubuntu 21.04 (Hirsute Hippo) pre-releases](http://wiki.laptop.org/go/IIAB/FAQ#What_OS_should_I_use.3F).  <sub><sub>[#2422](https://github.com/iiab/iiab/issues/2422)</sub></sub> <sub><sub>[#2585](https://github.com/iiab/iiab/issues/2585)</sub></sub> <sub><sub>[#2610](https://github.com/iiab/iiab/issues/2610)</sub></sub> <sub><sub>[#2624](https://github.com/iiab/iiab/issues/2624)</sub></sub>
- The account you use to administer IIAB (generally [iiab-admin](https://github.com/iiab/iiab/blob/master/roles/iiab-admin/README.rst#iiab-admin-readme)) no longer requires full sudo (root) access!  <sub><sub>[iiab/iiab-admin-console#345](https://github.com/iiab/iiab-admin-console/issues/345)</sub></sub>
  - Just add any Linux user to the `iiab-admin` Linux group, and they will be able to log into IIAB's Admin Console (box.lan/admin).
  - Read about IIAB's latest [security improvements](https://github.com/iiab/iiab/blob/master/roles/iiab-admin/README.rst#security) to help you keep your learning community safe.  <sub><sub>[PR #2573](https://github.com/iiab/iiab/pull/2573)</sub></sub>
- [IIAB's 1-line installer](http://download.iiab.io) now makes it easier than ever to join the IIAB community trying out experimental pre-release features.  All you need is the GitHub [Pull Request (PR) number](https://github.com/iiab/iiab-factory/blob/master/iiab#L244-L247).  <sub><sub>[PR iiab/iiab-factory#158](https://github.com/iiab/iiab-factory/pull/158)</sub></sub>
  - IIAB Apps can now be installed with a friendly command-line tool ([./runrole \<APP\>](https://github.com/iiab/iiab/blob/master/runrole)) if you prefer.  <sub><sub>[PR #2617](https://github.com/iiab/iiab/pull/2617)</sub></sub>
- [Ansible](http://wiki.laptop.org/go/IIAB/FAQ#What_is_Ansible_and_what_version_should_I_use.3F) <!--[2.10](https://docs.ansible.com/ansible/devel/porting_guides/porting_guide_2.10.html) and--> [3.0.0+](https://www.ansible.com/blog/ansible-3.0.0-qa) by Red Hat / IBM is overhauled <!--for 64-bit OS's--> with Python 3, now modularized using [Ansible Collections](https://github.com/ansible-collections/overview) in preparation for [April 2021](https://github.com/ansible/ansible/blob/devel/docs/docsite/rst/roadmap/ROADMAP_2_11.rst)'s [ansible-core 2.11](https://docs.ansible.com/ansible-core/devel/porting_guides/porting_guide_core_2.11.html) (formerly known as ansible-base) to help future-proof safer installation of IIAB apps/services.  <sub><sub>[PR #2527](https://github.com/iiab/iiab/pull/2527)</sub></sub> <sub><sub>[PR #2541](https://github.com/iiab/iiab/pull/2541)</sub></sub> <sub><sub>[PR #2655](https://github.com/iiab/iiab/pull/2655)</sub></sub> <sub><sub>[#2659](https://github.com/iiab/iiab/issues/2659)</sub></sub> <sub><sub>[#2689](https://github.com/iiab/iiab/issues/2689)</sub></sub> <sub><sub>[#2690](https://github.com/iiab/iiab/issues/2690)</sub></sub> <sub><sub>[#2721](https://github.com/iiab/iiab/issues/2721)</sub></sub>
- You can now choose a [medical](http://med.iiab.me/) layout (as used by the [Wiki Project Med Foundation](https://meta.wikimedia.org/wiki/Wiki_Project_Med)) when you install Internet-in-a-Box, in addition to the [usual choices](http://wiki.laptop.org/go/IIAB/FAQ#What_is_local_vars.yml_and_how_do_I_customize_it.3F): MIN-sized, MEDIUM-sized and BIG-sized.   <sub><sub>[PR iiab/iiab-factory#149](https://github.com/iiab/iiab-factory/pull/149)</sub></sub>
- IIAB's home page launches automatically (in the Chromium browser, after boot) if you install IIAB onto Raspberry Pi with desktop.  <sub><sub>[PR #2609](https://github.com/iiab/iiab/pull/2609)</sub></sub>
- Please also see the many new capabilities of [IIAB 7.0](https://github.com/iiab/iiab/wiki/IIAB-7.0-Release-Notes#whats-new) and [IIAB 7.1](https://github.com/iiab/iiab/wiki/IIAB-7.1-Release-Notes#whats-new) &mdash; and consider ["What might future versions bring?"](#what-might-future-versions-bring)

### What's Upgraded?

- IIAB's ability to set up Wi-Fi for offline community learning is better than ever.  Thanks especially to [Jerry Vonau](https://www.linkedin.com/in/jerry-vonau-6279055b/).  Optionally, you can _also_ connect your IIAB to the Internet &mdash; using the very same Wi-Fi hardware in your IIAB.  If you use the Linux command-line, it's usually as easy as 1-2-3:
  1. After IIAB's software is fully installed, run `sudo iiab-hotspot-off`
  2. Connect your IIAB to the building's Wi-Fi Internet &mdash; e.g. by running `raspi-config` if it's a Raspberry Pi, to enter the building's 2.4 GHz SSID and its password &mdash; or do the same thing using IIAB's Admin Console (box.lan/admin) > Control > Wifi Control.
  3. Run `sudo iiab-hotspot-on` then Reboot, to verify that "student" WiFi devices can once again connect to your IIAB!  _Note: "student" WiFi devices (i.e. your IIAB's WiFi client devices) are blocked from accessing the Internet [by default](https://github.com/iiab/iiab/blob/master/vars/local_vars_medium.yml#L102-L103)._
  4. **Separately:** get to know the `sudo ./iiab-network` command (if needed, run it in `/opt/iiab/iiab`) and also take a look at the IIAB Networking [README](https://github.com/iiab/iiab/tree/master/roles/network).
- [Nextcloud 21+](https://nextcloud.com/blog/nextcloud-hub-21-out-with-up-to-10x-better-performance-whiteboard-and-more-collaboration-features/) ([changelog](https://nextcloud.com/changelog/#latest21)) with URL _box/nextcloud_
- [Moodle 3.10+](https://docs.moodle.org/310/en/New_features) ([changelog](https://docs.moodle.org/dev/Moodle_3.10_release_notes)), 3.11 ETA [2021-05-10](https://docs.moodle.org/dev/Moodle_3.11_release_notes), with URL _box/moodle_ 
 <sub><sub>[PR #2674](https://github.com/iiab/iiab/pull/2674)</sub></sub>
- [WordPress 5.7+](https://wordpress.org/news/2021/03/esperanza/) ([5.6 field guide](https://make.wordpress.org/core/2020/11/20/wordpress-5-6-field-guide/), [5.7 field guide](https://make.wordpress.org/core/2021/02/23/wordpress-5-7-field-guide/)) with URL _box/wordpress_
- [Kolibri 0.14.6+](https://blog.learningequality.org/drumroll-please-kolibri-v0-14-has-taken-flight-f6cd4f7b2282) ([changelog](https://github.com/learningequality/kolibri/releases)), 0.14.7 ETA [2021-04-12](https://github.com/learningequality/kolibri/releases), can now export/import Kolibri Channels to/from USB drives, with URL _box/kolibri_  <sub><sub>[PR #2715](https://github.com/iiab/iiab/pull/2715)</sub></sub>
- [Kiwix 3.1.2-4](https://en.wikipedia.org/wiki/Kiwix) ([changelog](https://github.com/kiwix/kiwix-tools/blob/master/Changelog)) with URL _box/kiwix_
- [Calibre-Web 0.6.11+](https://github.com/janeczku/calibre-web#about) ([changelog](https://github.com/janeczku/calibre-web/releases)) with customizable URL's _box/books, box/libros, box/livres_  <sub><sub>[PR #2666](https://github.com/iiab/iiab/pull/2666)</sub></sub>
- [Calibre](https://calibre-ebook.com/whats-new) (4.12+ on Ubuntu and 3.39.1+ on Raspberry Pi OS/Debian) with URL _box:8080_  (same versions as IIAB 7.1)
- [Transmission 3.0](https://transmissionbt.com/) (or 2.94 on older OS's, see [changelog](https://github.com/transmission/transmission/releases)) BitTorrent client for content provisioning, with URL _box:9091_
- [Lokole 0.6.10+](https://github.com/iiab/iiab/tree/master/roles/lokole#lokole-readme) ([changelog](https://github.com/ascoderu/lokole/releases)) email for rural communities, students and teachers &mdash; with new options to sync email nightly.  With URL _box/lokole_  <sub><sub>[PR #2514](https://github.com/iiab/iiab/pull/2514)</sub></sub>
- [MediaWiki 1.35.1 LTS](https://www.mediawiki.org/wiki/MediaWiki_1.35) ([changelog](https://www.mediawiki.org/wiki/Release_notes/1.35#MediaWiki_1.35.1)) with URL _box/mediawiki_
- [Minetest 5.1.1 Server](https://www.minetest.net/) ([changelog](https://dev.minetest.net/Changelog#5.1.0_.E2.86.92_5.1.1)). Allows client machines with the 5.x Minetest app to run this Minecraft-like collaborative game in a shared virtual environment.  (same version as IIAB 7.1)
- [Sugarizer 1.4.0](https://groups.google.com/forum/m/#!topic/unleashkids/Zz0aYTPSPig) ([changelog](https://github.com/llaske/sugarizer/blob/master/CHANGELOG.md#140---2020-09-23)) using [Sugarizer Server 1.3.0](https://github.com/llaske/sugarizer-server/) ([changelog](https://github.com/llaske/sugarizer-server/blob/master/CHANGELOG.md#130---2020-10-11)) with URL _box/sugarizer_  (now with Debian support, thanks to [MongoDB 4.4.x](https://www.mongodb.com/collateral/mongodb-4.4-guide))  <sub><sub>[PR #2493](https://github.com/iiab/iiab/pull/2493)</sub></sub>
- [Node-RED 1.2.9+](https://nodered.org/blog/2020/10/15/version-1-2-released) ([changelog](https://github.com/node-red/node-red/blob/master/CHANGELOG.md), [docs](https://nodered.org/docs/)) with URL _box/nodered_
- [Gitea 1.13.7+](https://github.com/iiab/iiab/tree/master/roles/gitea#gitea-readme) ([changelog](https://github.com/go-gitea/gitea/releases), [blog](https://blog.gitea.io/)), 1.14.0 ETA [2021-03-27](https://github.com/go-gitea/gitea/milestone/76), lightweight self-hosted "GitHub" version control system, to learn to code collaboratively, with URL _box/gitea_
- [Elgg 2.3.16 LTS](https://elgg.org/) ([changelog](https://github.com/Elgg/Elgg/blob/2.3.16/CHANGELOG.md)) with URL _box/elgg_  <sub><sub>[PR #2664](https://github.com/iiab/iiab/pull/2664)</sub></sub>
- [phpMyAdmin 5.1.0](https://www.phpmyadmin.net/) ([changelog](https://github.com/phpmyadmin/phpmyadmin/releases)) for remote administration of MySQL  <sub><sub>[PR #2688](https://github.com/iiab/iiab/pull/2688)</sub></sub>
- [Node.js 14 LTS](https://nodejs.medium.com/node-js-version-14-available-now-8170d384567e) ([changelog](https://nodejs.org/en/blog/release/)), now across all apps  <sub><sub>[PR #2489](https://github.com/iiab/iiab/pull/2489)</sub></sub>
- usbmount 0.0.22 to automount USB sticks/drives ([containing teacher content, "instantly" displayed at http://box/usb](http://faq.iiab.io/#Can_teachers_display_their_own_content.3F))  <sub><sub>[#2491](https://github.com/iiab/iiab/issues/2491)</sub></sub>
- [MySQL (MariaDB) security](https://mariadb.com/kb/en/securing-mariadb/) enhanced  <sub><sub>[PR #2488](https://github.com/iiab/iiab/pull/2488)</sub></sub>
- [iiab-diagnostics](https://github.com/iiab/iiab/blob/master/scripts/iiab-diagnostics.README.md) now uses sprunge.us so [volunteers](http://internet-in-a-box.org/pages/contributing.html) can help you with remote IT support, redacting your passwords to protect your community's security  <sub><sub>[PR #2476](https://github.com/iiab/iiab/pull/2476)</sub></sub>

### What might future versions bring?

- "Fieldback" Community Analytics
  - (1) Friendly for village librarians, (2) Actionable for IT implementers, (3) Thorough for education/medical researchers  <sub><sub>[#1268](https://github.com/iiab/iiab/issues/1268)</sub></sub>
  - Charts showing usage hourly/daily/weekly/monthly  <sub><sub>[PR #2511](https://github.com/iiab/iiab/pull/2511)</sub></sub>
  - [Matomo](https://matomo.org/) for usage analytics, alongside some careful re-thinking of how IIAB teachers and content contributors can learn from users' needs.  <sub><sub>[#1762](https://github.com/iiab/iiab/issues/1762)</sub></sub>
- IIAB out-of-box guided discovery
  - Automatic installation of "Content Bouquets" during IIAB installation (up to 64 GB or 128 GB typically, "I want what she has!") so new implementers can pick a language &mdash; _then hit the ground running._  <sub><sub>[#1958](https://github.com/iiab/iiab/issues/1958)</sub></sub>
  - Updating & Versioning Infra for:
    1. Content Bouquets, Content Packs, Kolibri Channels (and Student Portfolios?).  Peer catalogs, relating to torrenting/mirroring below?  <sub><sub>[#857](https://github.com/iiab/iiab/issues/857)</sub></sub> <sub><sub>[#2553](https://github.com/iiab/iiab/issues/2553)</sub></sub>
    2. IIAB Apps "Registry" (might coordinate with point releases?)  <sub><sub>[PR #2533](https://github.com/iiab/iiab/pull/2533)</sub></sub>
    3. IIAB software (effectively point releases like 7.2.1?)
  - Torrent-like content interchange between IIAB's ("Maps might be enough for starters...possibly also including Satellite Photos?") as the Sneakernet-of-Alexandria grows more real!  <sub><sub>[PR #2572](https://github.com/iiab/iiab/pull/2572)</sub></sub>  
  - Better support for [Raspberry Pi Imager](https://www.raspberrypi.org/blog/raspberry-pi-imager-imaging-utility/) for effortless installs of prefab IIAB images  <sub><sub>[#2338](https://github.com/iiab/iiab/issues/2338)</sub></sub>
  - Enhanced [HOW-TO Videos](http://iiab.net/videos/) ([old view](http://iiab.net/info/videos/)) for enterprising implementers, teachers and students, with actionable subtitles in common languages.  Building upon [IIAB's YouTube channel](https://www.youtube.com/channel/UC0cBGCxr_WPBPa3IqPVEe3g).  <sub><sub>[#1975](https://github.com/iiab/iiab/issues/1975)</sub></sub>
  - Out-of-box experience/guidance on our most popular OS (Raspberry Pi OS With Desktop) ?  <sub><sub>[#1979](https://github.com/iiab/iiab/issues/1979)</sub></sub>
- Local Search Engine across most/all IIAB Content  <sub><sub>[#2429](https://github.com/iiab/iiab/issues/2429)</sub></sub>
- For a more detailed list, see the [Internet-in-a-Box (IIAB) 8.0 Milestone](https://github.com/iiab/iiab/milestone/8)

### Credits

Thank you e-v-e-r-y-o-n-e for building your own DIY Library of Alexandria.  To serve One & All.

Building on this software and designs contributed by Nzolantima Swasisa, Nathan Koops, Shanti Bhardwa, Mir Rodríguez Lombardo, Mitra Ardron, Kurt Maier, T.K. Kang, Eric Nitschke, César López-Natarén, Joshua Kanani, Josh Dennis, Arky R., Matt Johnson, James Heilman, Sam Zidovetzki, Reno McKenzie, Anish Mangal, Mikko Kotila, Avni Khatri, Blondel Mondésir, Evelyn Fitzgerald, George Hunt, Tim Moody, Jerry Vonau, Adam Holt — among many other contributors !

_Not just in your own community &mdash; but by keeping in touch with our [global volunteer community network](http://internet-in-a-box.org/pages/contributing.html) ([http://OFF.NETWORK](http://OFF.NETWORK)) each of you are providing the lifeblood "fieldback" &mdash; that keeps us motivated enabling Internet-in-a-Box's quality content collaborations across ALL communities!_

<!--[[Many Contributors TBA](http://internet-in-a-box.org/pages/contributing.html)]-->

Join our Thursday calls if you too can help: [MINUTES.IIAB.IO](http://MINUTES.IIAB.IO)

Frequently Asked Questions: [FAQ.IIAB.IO](http://FAQ.IIAB.IO)

### Known Issues

- If you connect your IIAB's internal Wi-Fi to the Internet over 5 GHz, you'll prevent older laptops/phones/tablets (which require 2.4 GHz) from connecting to your IIAB's internal hotspot, if `wifi_up_down: True` was set e.g. in [/etc/iiab/local_vars.yml](http://wiki.laptop.org/go/IIAB/FAQ#What_is_local_vars.yml_and_how_do_I_customize_it.3F)
- [64-bit Raspberry Pi OS](http://wiki.laptop.org/go/IIAB/FAQ#What_OS_should_I_use.3F) is NOT supported, as of March 2021.  The Raspberry Pi's internal Wi-Fi hotspot may work initially, but web pages will then load 10X or 100X more slowly (if at all) when using [firmware 7.45.18.0](https://github.com/iiab/iiab/issues/823#issuecomment-662285202) for 32 Wi-Fi client devices.  If you do not need more than about 6 Wi-Fi client devices, a workaround is to set `wifi_hotspot_capacity_rpi_fix: False` in [/etc/iiab/local_vars.yml](http://wiki.laptop.org/go/IIAB/FAQ#What_is_local_vars.yml_and_how_do_I_customize_it.3F), to instead use firmware 7.45.229 <sub><sub>[#2422](https://github.com/iiab/iiab/issues/2422)</sub></sub>
- [Ubuntu Desktop 20.10+](http://wiki.laptop.org/go/IIAB/FAQ#What_OS_should_I_use.3F) is NOT yet supported, as of December 2020.  It will fail to allow client devices to connect to (e.g. Raspberry Pi's) internal hotspot.  A temporary workaround is to edit `/etc/default/networkd-dispatcher` to read just `networkd_dispatcher_args=""` and run `sudo ip link set ap0 up`  <sub><sub>[#2585](https://github.com/iiab/iiab/issues/2585)</sub></sub>
- If you're booting from a USB device (e.g. an external disk or flash drive) please set `usb_lib_enabled: False` in [/etc/iiab/local_vars.yml](http://wiki.laptop.org/go/IIAB/FAQ#What_is_local_vars.yml_and_how_do_I_customize_it.3F) prior to installing IIAB, so that your filesystem is not viewable at http://box/usb.  You can also do this after installing IIAB, using Admin Console (http://box.lan/admin) > Content > Services Enabled > USB based content libraries (uncheck the checkbox) > Save Configuration > Install Configured Options &mdash; give it 1-2 minutes and then check that this completed in Utilities (menu) > Display Job Status &mdash; and finally reboot.   <sub><sub>[#2552](https://github.com/iiab/iiab/issues/2552)</sub></sub>
- The 1st boot of an IIAB microSD card should NOT occur in a Raspberry Pi Zero W, as this can freeze or worse corrupt the microSD card, failing to expand (resize) the main partition.  If you do need to resize: make sure the 1st boot of your IIAB microSD card happens in a Raspberry Pi 3, 3 B+ or 4.  <sub><sub>[#2517](https://github.com/iiab/iiab/issues/2517)</sub></sub>
- If you install [Lokole](https://github.com/iiab/iiab/blob/master/roles/lokole/README.rst#lokole-readme) for rural/offline email, IIAB shutdowns can be delayed by 90 seconds.  <sub><sub>[#2526](https://github.com/iiab/iiab/issues/2526)</sub></sub><!-- - In early September 2020, the former Raspberry Pi OS kernel #1333 (as shown by `uname -a` output) caused WiFi outages every minute or so e.g. with shaw.ca routers.  While this bug was not caused by IIAB, it caused serious problems with some IIAB learning hotspots (possibly depending on what WiFi router connects the IIAB to the Internet?)  RaspiOS _might_ have partially fixed this on 2020-09-18: run `apt update` then install RaspiOS's new kernel package to check (also includes a #1333 kernel, confusingly!)  Or if that really doesn't solve the problem, [rpi-update](https://github.com/Hexxeh/rpi-update) can quickly upgrade you to a newer-though-experimental kernel (if you dare!)  <sub><sub>[#2497](https://github.com/iiab/iiab/issues/2497)</sub></sub>-->
- Node.js applications like Asterisk/FreePBX, Node-RED and Sugarizer won't work on Raspberry Pi Zero W (ARMv6) if you installed Node.js while on RPi 3, 3 B+ (ARMv7) or RPi 4 (ARMv8).  If necessary, run `apt remove nodejs` or `apt purge nodejs` then `rm /etc/apt/sources.list.d/nodesource.list; apt update` then ([attempt!](https://nodered.org/docs/hardware/raspberrypi#swapping-sd-cards)) to [install Node.js](https://github.com/iiab/iiab/blob/master/roles/nodejs/tasks/main.yml) _on the Raspberry Pi Zero W itself_ (a better approach than "cd /opt/iiab/iiab; ./runrole nodejs" is to try `apt install nodejs` or try installing the tar file mentioned at [#2082](https://github.com/iiab/iiab/issues/2082#issuecomment-569344617)).  You might also need `apt install npm`.  Whatever versions of Node.js and npm you install, make sure `/etc/iiab/iiab_state.yml` contains the line `nodejs_installed: True` (add it if nec!)  Finally, proceed to install Asterisk/FreePBX, Node-RED and/or Sugarizer.  <sub><sub>[#1799](https://github.com/iiab/iiab/issues/1799)</sub></sub>
- A few residual issues may remain at: https://github.com/iiab/iiab/milestone/7