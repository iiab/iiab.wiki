<!--# Guia Técnica para Contribuidores (ES)-->

Este documento es una guía paso a paso sobre cómo instalar y conocer el software [Internet-in-a-Box (IIAB)](https://internet-in-a-box.org).  <!--The guide describes how to download packages, install software, and so on.-->  ¡Animamos a todos los posibles colaboradores a utilizar esta guía para probar IIAB!

<img src="https://download.iiab.io/content/axim-ghana-2015m.jpg">

### **_Tequio es el trabajo colectivo que se hace en beneficio de la propia comunidad. -México_**
<!--## **_Tolerance is the first principle of community; it is the spirit which conserves the best that all men think. - Helen Keller_**-->

# :bookmark_tabs: Tabla de contenidos

1. [Antes de empezar](#goggles-Antes-de-empezar)
2. [Requerimientos](#hammer-Requerimientos)
3. [Ejemplos para Empezar](#construction_worker-Ejemplos-para-Empezar)
   1. [Instalar IIAB en una Raspberry Pi](#Instalar-iiab-en-una-raspberry-pi)
   2. [Instalar IIAB en una laptop o PC antigua](#instalar-iiab-en-una-laptop-o-pc-antigua)
   3. [Instalar IIAB en una Máquina Virtual](#instalar-iiab-en-una-máquina-virtual)
4. [Comprendiendo Ansible](#female_detective-Comprendiendo-Ansible)
5. [Compartir Pantalla de Bajo Ancho de Banda](#technologist-Compartir-Pantalla-de-Bajo-Ancho-de-Banda)
6. [Reportar un Error](#bowtie-Reporta-un-Error)
7. [Contribuye](#mechanic-Contribuye)
8. [Muestra tu apoyo](#open_hands-Muestra-tu-apoyo)
9. [Agradecimientos](#Agradecimientos)

## :goggles: Antes de empezar

IIAB ([video introduction](https://youtu.be/S79H7vYRMuM)) funciona en varios sistemas operativos GNU/Linux como Raspberry Pi OS, Ubuntu, Debian y dash, Linux Mint y posiblemente también en otras distribuciones Linux,[ ¡si inviertes el esfuerzo!](https://github.com/iiab/iiab/wiki/IIAB-Platforms#operating-systems)

Puedes instalar IIAB en Raspberry Pi 3, 3 B+, 4, 400, 5 o en una laptop/PC x86_64. También es posible ejecutar IIAB en el Raspberry Pi Zero W de [$10 o en el Raspberry Pi Zero] (https://www.raspberrypi.com/products/raspberry-pi-zero-w/) o la [Raspberry Pi Zero 2 W de $15] (https://www.raspberrypi.com/products/raspberry-pi-zero-2-w/),también es posible, si insertas una tarjeta microSD IIAB que funcione. 

En hardware similar a PC (x86_64), consulte la sección de [hardware de nuestra FAQ(Preguntas frecuentes)](https://wiki.iiab.io/go/FAQ#What_hardware_should_I_use%3F) para conocer los requisitos de memoria, almacenamiento y red. También considere instalar IIAB en una VM (máquina virtual), por ejemplo, para fines de prueba.

Por favor, evita Docker, ya que nuestro aprovisionamiento de [Ansible](#female_detective-understanding-ansible) requiere acceso de bajo nivel al sistema operativo.

En todos los casos, consulta la [FAQ.IIAB.IO](https://wiki.iiab.io/go/FAQ) y los videos tutoriales en el [canal de YouTube](https://www.youtube.com/channel/UC0cBGCxr_WPBPa3IqPVEe3g) de Internet-in-a-Box. Además, no te olvides de revisar nuestros [próximos hitos](https://github.com/iiab/iiab/milestones) en GitHub.

_Para empezar, la mayoría de la gente debería usar el instalador de 1 línea de IIAB para obtener la última versión: https://download.iiab.io_

O si tienes prisa, y tienes una Raspberry Pi a la mano, y no te importa una versión anterior del software, [instala una IIAB](https://github.com/iiab/iiab/wiki/Raspberry-Pi-Images-~-Summary#iiab-images-for-raspberry-pi) directamente a una tarjeta SD (que se puede insertar inmediatamente en casi cualquier Raspberry Pi).

Por el contrario, si eres tradicionalista, puedes instalar IIAB [paso a paso desde cero](https://github.com/iiab/iiab/wiki/IIAB-Installation#do-everything-from-scratch).

En cualquier caso: después de instalar el software IIAB, ten paciencia al descargar contenido a través de una conexión a Internet lenta, ¡ya que esto puede tardar varias horas!.

## :hammer: Requerimientos

* Hardware: A $35+ Raspberry Pi, or a fresh x86_64 laptop/PC/VM
* OS: Una [muy reciente](https://github.com/iiab/iiab/wiki/IIAB-Platforms#operating-systems) versión de [Raspberry Pi OS, Ubuntu, Debian o Linux Mint](https://wiki.iiab.io/go/FAQ#What_OS_should_I_use%3F)
* Un [conocimiento básico de Linux](https://www.linuxjournal.com/content/linux-command-line-interface-introduction-guide) ,¡puede ayudar!
<!--* A Text Editor like [nano](https://www.nano-editor.org/docs.php)-->
<!--* Linux Terminal-->

## :construction_worker: Ejemplos para Empezar

Para ayudar a los nuevos colaboradores a empezar con IIAB, proporcionamos 3 ejemplos de rutas de instalación a continuación.

Si es necesario, también son posibles [otras plataformas](https://github.com/iiab/iiab/wiki/IIAB-Platforms).

### Instalar IIAB en una Raspberry Pi

<!--      - Manual steps that are NO LONGER NECESSARY:
        - Instead of (1) above: If your Raspberry Pi is ["headless"](https://www.raspberrypi.com/documentation/computers/configuration.html#setting-up-a-headless-raspberry-pi) (i.e. doesn't have an attached screen) pre-enable SSH by placing a [file named `ssh` without any extension](https://www.raspberrypi.com/documentation/computers/remote-access.html#enabling-the-server) onto the boot partition of the microSD card.
        - Instead of (2) above: If your Raspberry Pi is "headless", you also need to [set up its username and password in advance](https://www.raspberrypi.com/documentation/computers/configuration.html#configuring-a-user), within `userconf.txt` on the boot partition of the microSD card.
        - Instead of (3) above: If necessary, you can set up [wpa_supplicant.conf for headless Wi-Fi](https://www.raspberrypi.com/documentation/computers/configuration.html#configuring-networking-2) in advance. -->

1. Instala el sistema operativo de Raspberry, [64-bit Raspberry Pi OS](https://www.raspberrypi.com/software/operating-systems/#raspberry-pi-os-64-bit) en una tarjeta microSD: <!-- usando la [imagen de 64-bit más reciente ](https://www.raspberrypi.com/software/operating-systems/#raspberry-pi-os-64-bit): -->
   1. **_Si tienes una PC, LAPTOP O MAC:_**
      - Tu laptop, PC or Mac debe tener una ranura incorporada para tarjetas SD, o un [lector de tarjetas USB externo](https://www.amazon.com/Best-Sellers-Computer-Memory-Card-Readers/zgbs/pc/516872) (típicamente de $10).
        1. Inserte una tarjeta microSD en blanco o nueva.
      - Instala [Raspberry Pi Imager 1.8.5+](https://www.raspberrypi.com/software/) en tu computadora, después corre el programa.
      - Use las **Opciones Avanzadas del Raspberry Pi Imager (botón de engranaje ⚙️ en la parte inferior derecha, o Ctrl-Shift-X)** para preconfigurar su tarjeta microSD:
        1. Habilita [SSH](https://www.baeldung.com/cs/ssh-intro)
        2. Establece un nombre de usuario y contraseña. 
        3. SI NO TIENE UN CABLE ETHERNET (para conectarse a Internet) PARA SU Raspberry Pi, entonces "Configure la red Wi-Fi" (ingrese un SSID y contraseña de Wi-Fi válidos).
      - Instale el sistema operativo Raspberry Pi OS de 64 bits en su tarjeta microSD:
        1. Clic **ELIJA OS (Sistema Operativo)** para seleccionar cualquier versión de 64-bits de Raspberry Pi OS.
        2. Clic **ELIJA ALMACENAMIENTO** para seleccionar la tarjeta microSD donde se guardará la imagen del sistema.
        3. Clic **SIGUIENTE** y ,¡confirmar!.Escribir el sistema operativo en su tarjeta microSD tardará unos minutos.
   2. **_O USE UNA RASPBERRY PI:_**
      - Su Raspberry Pi DEBE estar conectada a un teclado, un mouse, una pantalla y a Internet a través de un cable Ethernet.
        - [Actualiza](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html#bootloader_update_stable) el gestor de arranque de su Raspberry Pi (especialmente si es anterior a 2023).
        - Inserte una tarjeta microSD en blanco o nueva en su Raspberry Pi.
      - [Mantenga presionada la tecla *SHIFT*](https://www.raspberrypi.com/documentation/computers/getting-started.html#install-over-the-network) mientras enciende el Raspberry Pi. En unos 4 minutos, debería aparecer el programa [Raspberry Pi Imager 1.8.5+](https://www.raspberrypi.com/software/) en la pantalla.
        -Opcionalmente: Puede usar las **Opciones Avanzadas (botón de engranaje ⚙️ en la esquina inferior derecha, o Ctrl-Shift-X)** para preconfigurar tu tarjeta microSD: (1) Habilite [SSH](https://www.baeldung.com/cs/ssh-intro) (2) Establecer nombre de usuario y contraseña. 
      - Instale el sistema operativo Raspberry Pi OS de 64 bits en su tarjeta microSD:
        1. Clic **ELIJA OS (Sistema Operativo)** para seleccionar cualquier versión de 64-bits de Raspberry Pi OS.
        2. Clic **ELIJA ALMACENAMIENTO** para seleccionar la tarjeta microSD donde se guardará la imagen del sistema.
        3. Clic **SIGUIENTE** y ,¡confirmar!.Escribir el sistema operativo en su tarjeta microSD tardará unos minutos.
      - Reinicie para iniciar el sistema operativo y vaya al paso 4.
2. Inserte la tarjeta microSD en el Raspberry Pi y enciéndalo.
3. Conecta tu Raspberry Pi a Internet, preferiblemente usando un cable Ethernet, para evitar confusiones durante la creación del punto de acceso Wi-Fi interno de IIAB.
   - Si no es posible usar un cable Ethernet, utiliza Wi-Fi para conectar tu Raspberry Pi a Internet.
   - Si tu Raspberry Pi es "headless", averigua su dirección IP (por ejemplo, en la red de tu hogar) para poder conectarte a él mediante SSH. Por lo general, es 192.168.0.x &mdash; .Utiliza la guía oficial de Raspberry Pi ["Encuentra la dirección IP de tu Raspberry Pi [IIAB]"](https://www.raspberrypi.com/documentation/computers/remote-access.html#ip-address).
If your Raspberry Pi is "headless", figure out its IP Address (e.g. on your home's network) so you can ssh into it.  Typically this is 192.168.0.x &mdash; use Raspberry Pi's official ["Find the IP address of your [IIAB] Raspberry Pi"](https://www.raspberrypi.com/documentation/computers/remote-access.html#ip-address) instructions or these [additional tips](https://www.raspberrypistarterkits.com/how-to/find-raspberry-pi-ip-address/).  (Ubuntu's own instructions for [determining the Pi’s IP address](https://ubuntu.com/tutorials/how-to-install-ubuntu-on-your-raspberry-pi#4-boot-ubuntu-server) are also useful!)
4. Open a Terminal on the Raspberry Pi, using an attached screen or a remote connection (e.g. `ssh username@192.168.0.x`), to run these commands:
   1. Make sure you're online.  To verify, run: `ping mit.edu`
   2. Run this to install IIAB: `curl iiab.io/install.txt | bash`
   3. Follow the on-screen instructions carefully!  Read ["What services (IIAB apps) are suggested during installation?"](https://wiki.iiab.io/go/FAQ#What_services_%28IIAB_apps%29_are_suggested_during_installation%3F) if you want to know more about (1) SMALL, (2) MEDIUM and (3) LARGE-sized IIAB installs.
   4. The Raspberry Pi might reboot in the first few minutes, after applying system/security updates.
   5. Run `sudo iiab` as many times as necessary, until it completes.  It might take 15 minutes, or it might take an hour or more — depending on CPU/bandwidth/disk/temperature and how you configured [/etc/iiab/local_vars.yml](https://wiki.iiab.io/go/FAQ#What_is_local_vars.yml_and_how_do_I_customize_it%3F)
   6. Finally, when you see "INTERNET-IN-A-BOX (IIAB) SOFTWARE INSTALL IS COMPLETE", photograph the [instructions](https://github.com/iiab/iiab-factory/blob/1c68b2700ecf52ec4db06071cbc341e8753da483/iiab#L580-L607).  See also: [Find the IP address of your [IIAB] Raspberry Pi](https://www.raspberrypi.com/documentation/computers/remote-access.html#ip-address)
   7. Reboot your IIAB (Raspberry Pi).
5. Browse to your IIAB's above-mentioned IP address (or try `http://box.lan`).  Explore and [install content](https://wiki.iiab.io/go/FAQ#How_do_I_customize_my_Internet-in-a-Box_home_page%3F) onto your IIAB!

### Instalar IIAB en una laptop o PC antigua
<!--(or another Linux OS with a graphical desktop)-->

1. Most any laptop or PC from the past decade should work (verify that its CPU is x86_64, also known as amd64).
2. Install the latest [Ubuntu Desktop](https://ubuntu.com/tutorials/install-ubuntu-desktop), [Ubuntu Server](https://ubuntu.com/tutorials/install-ubuntu-server), [Linux Mint](https://linuxmint.com/download.php) or [Debian (amd64)](https://www.debian.org/download) <!-- https://www.debian.org/distrib/netinst --> onto the laptop/PC.
3. Open a Terminal on the laptop/PC, to run these commands:
   1. Make sure you're online.  To verify, run: `ping mit.edu`
   2. Run this to install IIAB: `curl iiab.io/install.txt | bash`
   3. Follow the on-screen instructions carefully!  Read ["What services (IIAB apps) are suggested during installation?"](https://wiki.iiab.io/go/FAQ#What_services_%28IIAB_apps%29_are_suggested_during_installation%3F) if you want to know more about (1) SMALL, (2) MEDIUM and (3) LARGE-sized IIAB installs.
   4. Your laptop/PC might reboot in the first few minutes, after applying system/security updates.
   5. Run `sudo iiab` as many times as necessary, until it completes.  It might take 15 minutes, or it might take an hour or more — depending on CPU/bandwidth/disk and how you configured [/etc/iiab/local_vars.yml](https://wiki.iiab.io/go/FAQ#What_is_local_vars.yml_and_how_do_I_customize_it%3F)
   6. Finally, when you see "INTERNET-IN-A-BOX (IIAB) SOFTWARE INSTALL IS COMPLETE", photograph the [instructions](https://github.com/iiab/iiab-factory/blob/1c68b2700ecf52ec4db06071cbc341e8753da483/iiab#L580-L607).  See also: [Find the IP address of your [IIAB] Raspberry Pi](https://www.raspberrypi.com/documentation/computers/remote-access.html#ip-address) (even if your IIAB is not a Raspberry Pi!)
   7. Reboot your IIAB (laptop/PC).
4. Browse to your IIAB's above-mentioned IP address (or try `http://box.lan`).  Explore and [install content](https://wiki.iiab.io/go/FAQ#How_do_I_customize_my_Internet-in-a-Box_home_page%3F) onto your IIAB!

### Instalar IIAB en una Máquina Virtual

1. Both these VM (virtual machine) methods work well on Linux, Windows Pro and Macs: (on Windows Home, try VirtualBox)
   - **[Install Multipass](https://multipass.run/install) to get moving quickly:**
     * Create an Ubuntu Server 24.04 VM:
       * On Linux: Set up a basic VM, by running `multipass launch -n box -c 2 -m 2G -d 25G` _**OR**_ if you want your VM to also get an IP Address like 192.168.0.x from your home router, be cautious with [canonical/multipass#2537](https://github.com/canonical/multipass/issues/2537#issuecomment-1112142981) and run these 2 commands run as root BEFORE you create/launch the VM: `snap install lxd` then `multipass set local.driver=lxd`.  If so, confirm your PC's gateway interface is `enp1s0` by running `multipass networks`, and finally create the VM by running: `multipass launch -n box -c 2 -m 2G -d 25G --network enp1s0`
       * On Windows Pro: Set up a basic VM, by running `multipass launch -n box -c 2 -m 2G -d 25G` (getting your VM to also have an IP Address like 192.168.0.x from your home router is tricky on Windows, but if you want to try: run `multipass networks` and read [canonical/multipass#2500](https://github.com/canonical/multipass/issues/2500#issuecomment-1083206182)).  IN ALL CASES: Keep the VM named `box` on Windows, to simplify your life!  Why?  As of 2024, Multipass still [requires](https://github.com/iiab/calibre-web/wiki#wrench-installation) that `/etc/hostname` (within any VM on Windows) never deviate from the original name of the VM ([#255](https://github.com/canonical/multipass/issues/255), [#3346](https://github.com/canonical/multipass/issues/3346)), otherwise the VM can never be rebooted!
       * On Mac: Confirm your gateway interface is `en0` (e.g. by running `multipass networks`) and if so create the VM by running `multipass launch -n box -c 2 -m 2G -d 25G --network en0` (your VM should also get an IP Address like 192.168.0.x from your home router).
     * Run `multipass shell box` to shell into the VM you just created.
     * _Jump to Step 2. below!_
   - **Or install [VirtualBox](https://www.virtualbox.org/wiki/Downloads) &mdash; as of August 2024, this required a [VirtualBox test build](https://apple.stackexchange.com/questions/422565/does-virtualbox-run-on-apple-silicon/463521#463521) on new M1/M2/M3/M4 Macs:**  <!-- and Alternative Option:** --><!-- * Prior to October 2022, VirtualBox did not run on Macs with M1 or M2 chips.  As of 2023, the VirtualBox M1/M2 warning (above) still applies (but can possibly be ignored?!) --> <!--     * CAUTION: Content such as Wikipedia (all ZIM files) does not yet work on M1/M2/M3/M4 Macs, no matter what virtualization product you use (Multipass, Parallels, VirtualBox, VMWare or UTM).  See [#3039](https://github.com/iiab/iiab/issues/3039) for more details. --> <!--     * _Finally if you also have a Raspberry Pi,_ one alternative (bypassing all other steps below) is to very directly install a [pre-built IIAB image](https://github.com/iiab/iiab/wiki/Raspberry-Pi-Images-~-Summary#iiab-images-for-raspberry-pi) onto any microSD card (instead of a VM, done!) --> <!--     * CAUTION: The catch (similar to above!) is that [Raspberry Pi Imager](https://www.raspberrypi.com/software/) may not run well on M1/M2 Macs.  See [raspberrypi/rpi-imager#235](https://github.com/raspberrypi/rpi-imager/issues/235) for details, e.g. if necessary Macs with M1/M2 chips can run the [Rosetta 2](https://en.wikipedia.org/wiki/Rosetta_(software)#Rosetta_2) emulator.  (If so you can install this by running `softwareupdate --install-rosetta` at the macOS Terminal command-line, and then try running Raspberry Pi Imager via emulation.) --> <!--     * Then [run Raspberry Pi Imager](https://github.com/iiab/iiab/wiki/Raspberry-Pi-Images-~-Installation#macos), as outlined in [IIAB Docs](https://github.com/iiab/iiab/wiki/Raspberry-Pi-Images-~-Summary#iiab-images-for-raspberry-pi).  See [raspberrypi/rpi-imager#235](https://github.com/raspberrypi/rpi-imager/issues/235) for more details. -->
     * Download and install a Virtual Machine (VM) that contains a [very recent version of Ubuntu, Debian, or Mint](https://github.com/iiab/iiab/wiki/IIAB-Platforms), e.g. from the [Linux Images website](https://www.linuxvmimages.com/).  Or create your own VM by freshly installing an appropriate OS, remembering to:
       - Use VirtualBox to set the VM's Network > Adapter 1 > Enable Network Adapter > **Attached to: Bridged Adapter**, so that other devices in your home/office will be able to browse this IIAB (as the final step below).
       - Use VirtualBox to set the VM's System > Processor > **Processor(s): 2** if you want your VM to reboot more reliably.
       - On Mac: You may have to open System Preferences > Security & Privacy > click on the padlock to allow VirtualBox to be installed.  Follow the on-screen instructions to update the app privileges while installing.
     * Use VirtualBox to turn on (boot up) the VM.
2. At the command-line in the running VM (open a Terminal if necessary!) run these commands:
   1. Make sure you're online.  To verify, run: `ping mit.edu`
   2. Run this to install IIAB: `curl iiab.io/install.txt | bash`
   3. Follow the on-screen instructions carefully!  Read ["What services (IIAB apps) are suggested during installation?"](https://wiki.iiab.io/go/FAQ#What_services_%28IIAB_apps%29_are_suggested_during_installation%3F) if you want to know more about (1) SMALL, (2) MEDIUM and (3) LARGE-sized IIAB installs.
   4. The VM might reboot in the first few minutes, after applying system/security updates.
   5. Run `sudo iiab` as many times as necessary, until it completes.  It might take 15 minutes, or it might take an hour or more — depending on CPU/bandwidth/disk and how you configured [/etc/iiab/local_vars.yml](https://wiki.iiab.io/go/FAQ#What_is_local_vars.yml_and_how_do_I_customize_it%3F)
   6. Finally, when you see "INTERNET-IN-A-BOX (IIAB) SOFTWARE INSTALL IS COMPLETE", photograph the [instructions](https://github.com/iiab/iiab-factory/blob/1c68b2700ecf52ec4db06071cbc341e8753da483/iiab#L580-L607).  See also: [Find the IP address of your [IIAB] Raspberry Pi](https://www.raspberrypi.com/documentation/computers/remote-access.html#ip-address) (even if your IIAB is not a Raspberry Pi!)
   7. Reboot your IIAB (VM).
3. Browse to your IIAB's above-mentioned IP address (or try `http://box.lan`).  Explore and [install content](https://wiki.iiab.io/go/FAQ#How_do_I_customize_my_Internet-in-a-Box_home_page%3F) onto your IIAB!

## :female_detective: Comprendiendo Ansible

IIAB utiliza [Ansible](https://wiki.iiab.io/go/FAQ#What_is_Ansible_and_what_version_should_I_use%3F) para instalar y configurar todos los paquetes de software. Ansible utiliza [playbooks](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks.html) (a partir de ahora los llamaremos [roles](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_reuse_roles.html)) como archivos de instrucciones legibles por humanos, en formato [YAML](https://yaml.org/). Un ejemplo de rol de IIAB es `1-prep` (Etapa 1) aquí:

```
├── roles
│   ├── 1-prep
│   │   ├── defaults
│   │   │   └── main.yml (Variables de Rol, también se puede definir en: /opt/iiab/iiab/vars/default_vars.yml, y sobreescrito por /etc/iiab/local_vars.yml)
│   │   ├── README.adoc
│   │   ├── tasks
│   │   │   ├── main.yml (acciones [Módulos de Ansible] que instalan este rol)
│   │   │   └── ...
│   │   └── templates
│   │       ├── iiab.env.j2 (o cualquier archivo de texto, que utilice plantillas Jinja2 e.j. {% <variable> %}, para reemplazar los valores de las variables de Ansible)
│   │       └── ...
│   ├── 2-common
│   │   ├── README.adoc
│   │   ├── tasks
│   │   └── templates
```

Ansible instala IIAB en etapas, empezando por la inicialización (0-init), luego las etapas 1 a 9, y finalmente configura la red:

- [0-init](https://github.com/iiab/iiab/tree/master/roles/0-init)
- [1-prep](https://github.com/iiab/iiab/tree/master/roles/1-prep)
- [2-common](https://github.com/iiab/iiab/tree/master/roles/2-common)
- [3-base-server](https://github.com/iiab/iiab/tree/master/roles/3-base-server)
- [4-server-options](https://github.com/iiab/iiab/tree/master/roles/4-server-options)
- [5-xo-services](https://github.com/iiab/iiab/tree/master/roles/5-xo-services)
- [6-generic-apps](https://github.com/iiab/iiab/tree/master/roles/6-generic-apps)
- [7-edu-apps](https://github.com/iiab/iiab/tree/master/roles/7-edu-apps)
- [8-mgmt-tools](https://github.com/iiab/iiab/tree/master/roles/8-mgmt-tools)
- [9-local-addons](https://github.com/iiab/iiab/tree/master/roles/9-local-addons)
- [network](https://github.com/iiab/iiab/tree/master/roles/network)

 Haz clic en los 10 Etapas y el rol de red de arriba para obtener descripciones de sus propósitos específicos.

En resumen, Ansible [recopila información del sistema](https://github.com/iiab/iiab/blob/master/scripts/local_facts.fact) (utilizando [facts](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_vars_facts.html)) de Ansible, para establecer variables de Ansible, que guían el proceso de instalación de software de IIAB. La ejecución sigue una secuencia de pasos en cascada:

1. El script bash [./iiab-install](https://github.com/iiab/iiab/blob/master/iiab-install)(en /opt/iiab/iiab) utiliza Ansible para ejecutar [/opt/iiab/iiab/iiab-stages.yml](https://github.com/iiab/iiab/blob/master/iiab-stages.yml)

2. `iiab-stages.yml` llama a 9+ etapas (estos son los directorios numerados anteriores, en [/opt/iiab/iiab/roles](https://github.com/iiab/iiab/tree/master/roles)) y luego el rol de red.Evita repetir las 9 etapas principales de instalación (en caso de problemas de Internet, etc.) utilizando un contador en ("STAGE") `/etc/iiab/iiab.env` (Aparte: la [network](https://github.com/iiab/iiab/tree/master/roles/network) el rol también se puede ejecutar más tarde usando [./iiab-network](https://github.com/iiab/iiab/blob/master/iiab-network))

3. Cada etapa tiene un `<role>/tasks/main.yml` <!--(formerly &lt;role&gt;/meta/main.yml)--> para invocar todos los roles y tareas necesarios.

Por favor, consulte las páginas de [Arquitectura de IIAB](https://github.com/iiab/iiab/wiki/IIAB-Architecture) y [Variables de IIAB]( https://github.com/iiab/iiab/wiki/IIAB-Variables) para más detalles.

Por favor, también revise "¿Qué es Ansible y qué versión debería usar?" en las [Preguntas Frecuentes](https://wiki.iiab.io/go/FAQ).

Para conocer más detalles sobre cómo IIAB instala la última versión de Ansible, consulte: [/opt/iiab/iiab/scripts/ansible](https://github.com/iiab/iiab/blob/master/scripts/ansible)

## :technologist: Compartir Pantalla de Bajo Ancho de Banda

¡La colaboración en vivo con países en vías de desarrollo a través de conexiones de bajo ancho de banda es posible!

Todos podrán escribir simultáneamente en la misma [Terminal Linux (command-line interface)](https://www.linuxjournal.com/content/linux-command-line-interface-introduction-guide).

Instrucciones:

1. Invita personas a [ssh](https://www.baeldung.com/cs/ssh-intro) tu Internet-in-a-Box (IIAB).
   1. Para simplificarlo, pide a cada persona iniciar sesión en la misma cuenta, e.j. username [iiab-admin](https://github.com/iiab/iiab/tree/master/roles/iiab-admin#readme).
   2. Puedes recordar a todos los que ya han iniciado sesión en tu IIAB, ejecutando:<br>`sudo wall "¡Hola a todos! Recuerden iniciar sesión como username iiab-admin"`
2. El [comando screen](https://linuxize.com/post/how-to-use-linux-screen/) debería estar ya instalado. Pero si no es así, ejecuta:
`sudo apt install screen`
       -Más tarde podrías considerar las características más avanzadas de [tmux](https://www.hamvocke.com/blog/a-quick-and-easy-guide-to-tmux/) y/o [byobu](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-byobu-for-terminal-management-on-ubuntu-16-04.amp).
3. Ejecuta `screen -ls` para ver si alguien más ya ha iniciado una sesión de pantalla:
   - Si ves "There is a screen on:", entonces ejecuta screen -x para unirte a una sesión de pantalla preexistente.
   - Si NO ves "There is a screen on:", entonces eres la primera persona en llegar, así que ejecuta screen para iniciar una sesión de pantalla para todos.
4. ¡Todos los que estén conectados ahora pueden escribir y ejecutar comandos juntos!
5. Escribe **Ctrl-a ?** para obtener ayuda.
Si deseas la [compleción de tabulador](https://en.wikipedia.org/wiki/Command-line_completion) durante futuras sesiones de pantalla, ejecuta: `echo "defshell -bash" >> ~/.screenrc`
6.Si quieres terminar la sesión para todos, escribe: `exit`
7. Opcional: [consejos avanzados](https://gist.github.com/jctosta/af918e1618682638aa82).

## :bowtie: Reporta un Error

Por favor, publica informes de errores y solicitudes de funciones en GitHub aquí:

https://github.com/iiab/iiab/issues _(Da clic en **New issue**)_

## :mechanic: Contribuye

¡Tus contribuciones, informes de campo y solicitudes de funciones son BIENVENIDAS!

**_Consulta también ["How can I help?"](https://wiki.iiab.io/go/FAQ#How_can_I_help%3F) en [FAQ.IIAB.IO](https://wiki.iiab.io/go/FAQ) y considera [contactarnos](https://wiki.iiab.io/go/FAQ#What_are_the_best_places_for_community_support%3F) directamente. ¡Gracias!_**

## :open_hands: Muestra tu apoyo

¡Dale una ⭐ (Sobre el URL https://github.com/iiab/iiab) si te gusta este proyecto!

## Agradecimientos

Profundo agradecimiento a [Arky](https://github.com/arky) quien inspiró y escribió la [Guía para Contribuidores de IIAB](https://github.com/iiab/iiab/wiki/IIAB-Contributors-Guide) original en 2017.
