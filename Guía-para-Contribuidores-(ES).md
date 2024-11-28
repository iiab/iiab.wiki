<!--# Guia Técnica para Contribuidores (ES)-->

Este documento es una guía paso a paso sobre cómo instalar y conocer el software [Internet-in-a-Box (IIAB)](https://internet-in-a-box.org).  <!--The guide describes how to download packages, install software, and so on.-->  ¡Animamos a todos los posibles colaboradores a utilizar esta guía para probar IIAB!

<img src="https://download.iiab.io/content/axim-ghana-2015m.jpg">

### **_Tequio es el trabajo colectivo que se hace en beneficio de la propia comunidad. -México_**
<!--## **_Tolerance is the first principle of community; it is the spirit which conserves the best that all men think. - Helen Keller_**-->

# :bookmark_tabs: Indice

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

IIAB ([Video introductorio](https://youtu.be/S79H7vYRMuM)) funciona en varios sistemas operativos GNU/Linux como Raspberry Pi OS, Ubuntu, Debian, Linux Mint - y posiblemente también en otras distribuciones Linux, [¡si inviertes el esfuerzo!](https://github.com/iiab/iiab/wiki/IIAB-Platforms#operating-systems)

Puedes instalar IIAB en Raspberry Pi 3, 3 B+, 4, 400, 5 o en una laptop/PC x86_64. También es posible ejecutar la IIAB en una Raspberry Pi Zero W de [$10 o en el Raspberry Pi Zero](https://www.raspberrypi.com/products/raspberry-pi-zero-w/) o la [Raspberry Pi Zero 2 W de $15](https://www.raspberrypi.com/products/raspberry-pi-zero-2-w/), o bien, si insertas una tarjeta microSD IIAB que funcione. 

En hardware similar a PC (x86_64), consulte la sección de [hardware de nuestra FAQ(Preguntas frecuentes)](https://wiki.iiab.io/go/FAQ#What_hardware_should_I_use%3F) para conocer los requisitos de memoria, almacenamiento y red. También considere instalar IIAB en una VM (máquina virtual), por ejemplo, para fines de prueba.

Por favor, evita Docker, ya que nuestro aprovisionamiento de [Ansible](#female_detective-understanding-ansible) requiere acceso de bajo nivel al sistema operativo.

En todos los casos, consulta la [FAQ.IIAB.IO](https://wiki.iiab.io/go/FAQ) y los videos tutoriales en el [canal de YouTube](https://www.youtube.com/channel/UC0cBGCxr_WPBPa3IqPVEe3g) de Internet-in-a-Box. Además, no te olvides de revisar nuestros [próximos lanzamientos](https://github.com/iiab/iiab/milestones) en GitHub.

_Puedes instalar la última versión de IIAB con sólo una línea: https://download.iiab.io_

O si tienes prisa, y tienes una Raspberry Pi a la mano, y no te importa una versión anterior del software, [instala una IIAB](https://github.com/iiab/iiab/wiki/Raspberry-Pi-Images-~-Summary#iiab-images-for-raspberry-pi) directamente a una tarjeta SD (que se puede insertar inmediatamente en casi cualquier Raspberry Pi).

Por el contrario, si eres tradicionalista, puedes instalar IIAB [paso a paso desde cero](https://github.com/iiab/iiab/wiki/IIAB-Installation#do-everything-from-scratch).

En cualquier caso: después de instalar el software IIAB, ten paciencia al descargar contenido a través de una conexión a Internet lenta, ¡ya que esto puede tardar varias horas!

## :hammer: Requerimientos

* Hardware: Una Raspberry Pi de $35 o más, o en una nueva x86_64 laptop/PC/VM
* OS: Una [muy reciente](https://github.com/iiab/iiab/wiki/IIAB-Platforms#operating-systems) versión de [Raspberry Pi OS, Ubuntu, Debian o Linux Mint](https://wiki.iiab.io/go/FAQ#What_OS_should_I_use%3F)
* Un [conocimiento básico de Linux](https://openwebinars.net/blog/La-guia-definitiva-para-aprender-a-usar-la-terminal-de-Linux/) ([English version](https://www.linuxjournal.com/content/linux-command-line-interface-introduction-guide)), ¡puede ayudar!  ([Lección gratis de 1 hora](https://ubuntu.com/tutorials/command-line-for-beginners))
<!--* Un editor de texto como [nano](https://www.nano-editor.org/docs.php)-->
<!--* Linux Terminal-->

## :construction_worker: Ejemplos para Empezar

Para ayudar a los nuevos colaboradores a empezar con IIAB, proporcionamos 3 ejemplos de rutas de instalación a continuación.

(Si es necesario, también son posibles [otras plataformas](https://github.com/iiab/iiab/wiki/IIAB-Platforms).)

### Instalar IIAB en una Raspberry Pi

<!--      - Manual steps that are NO LONGER NECESSARY:
        - Instead of (1) above: If your Raspberry Pi is ["headless"](https://www.raspberrypi.com/documentation/computers/configuration.html#setting-up-a-headless-raspberry-pi) (i.e. doesn't have an attached screen) pre-enable SSH by placing a [file named `ssh` without any extension](https://www.raspberrypi.com/documentation/computers/remote-access.html#enabling-the-server) onto the boot partition of the microSD card.
        - Instead of (2) above: If your Raspberry Pi is "headless", you also need to [set up its username and password in advance](https://www.raspberrypi.com/documentation/computers/configuration.html#configuring-a-user), within `userconf.txt` on the boot partition of the microSD card.
        - Instead of (3) above: If necessary, you can set up [wpa_supplicant.conf for headless Wi-Fi](https://www.raspberrypi.com/documentation/computers/configuration.html#configuring-networking-2) in advance. -->

1. Instala el sistema operativo de Raspberry, [64-bit Raspberry Pi OS](https://www.raspberrypi.com/software/operating-systems/#raspberry-pi-os-64-bit) en una tarjeta microSD: <!-- usando la [imagen de 64-bit más reciente ](https://www.raspberrypi.com/software/operating-systems/#raspberry-pi-os-64-bit): -->
   1. **_SI TIENES UNA PC, LAPTOP O MAC:_**
      - Tu laptop, PC o Mac debe tener una ranura incorporada para tarjetas SD, o un [lector de tarjetas USB externo](https://www.amazon.com/Best-Sellers-Computer-Memory-Card-Readers/zgbs/pc/516872) (típicamente de $10).
         - Inserte una tarjeta microSD en blanco o nueva.
      - Instala [Raspberry Pi Imager 1.8.5+](https://www.raspberrypi.com/software/) en tu computadora, después corre el programa.
      - Use las **Personalización del SO (botón de engranaje ⚙️ en la parte inferior derecha, o Ctrl-Shift-X o en Mac: Command + Shift + X)** para preconfigurar su tarjeta microSD:
        1. Habilita [SSH](https://www.baeldung.com/cs/ssh-intro).
        2. Establece un nombre de usuario y contraseña. 
        3. SI NO TIENE UN CABLE ETHERNET (para conectarse a Internet) PARA SU Raspberry Pi, entonces "Configure la red Wi-Fi" (ingrese un SSID y contraseña de Wi-Fi válidos).
      - Instale el sistema operativo Raspberry Pi OS de 64 bits en su tarjeta microSD:
        1. Click **ELEGIR DISPOSITIVO** para seleccionar la Raspberry Pi que vas a utilizar. 
        2. Click **ELEGIR OS (Sistema Operativo)** para seleccionar cualquier versión de 64-bits de Raspberry Pi OS.
        3. Click **ELEGIR ALMACENAMIENTO** para seleccionar la tarjeta microSD donde se guardará la imagen del sistema.
        4. Click **SIGUIENTE** y, ¡confirmar! Escribir el sistema operativo en su tarjeta microSD tardará unos minutos.
   2. **_O USE UNA RASPBERRY PI:_**
      - Su Raspberry Pi DEBE estar conectada a un teclado, un mouse, una pantalla y a Internet a través de un cable Ethernet.
        - [Actualiza](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html#bootloader_update_stable) el gestor de arranque de su Raspberry Pi (especialmente si es anterior a 2023).
        - Inserte una tarjeta microSD en blanco o nueva en su Raspberry Pi.
      - [Mantenga presionada la tecla *SHIFT*](https://www.raspberrypi.com/documentation/computers/getting-started.html#install-over-the-network) mientras enciende el Raspberry Pi. En unos 4 minutos, debería aparecer el programa [Raspberry Pi Imager 1.8.5+](https://www.raspberrypi.com/software/) en la pantalla.
        
        - OPCIONALMENTE: Puede usar las **Personalización del SO (botón de engranaje ⚙️ en la esquina inferior derecha, o Ctrl-Shift-X o en Mac: Command + Shift + X)** para preconfigurar tu tarjeta microSD: (1) Habilite [SSH](https://www.baeldung.com/cs/ssh-intro) (2) Establecer nombre de usuario y contraseña. 
      - Instale el sistema operativo Raspberry Pi OS de 64 bits en su tarjeta microSD:
        1. Click **ELEGIR DISPOSITIVO** para seleccionar la Raspberry Pi que vas a utilizar. 
        2. Click **ELEGIR OS (Sistema Operativo)** para seleccionar cualquier versión de 64-bits de Raspberry Pi OS.
        3. Click **ELEGIR ALMACENAMIENTO** para seleccionar la tarjeta microSD donde se guardará la imagen del sistema.
        4. Click **SIGUIENTE** y, ¡confirmar! Escribir el sistema operativo en su tarjeta microSD tardará unos minutos.
      - Reinicie para iniciar el sistema operativo y vaya al paso 4.
2. Inserte la tarjeta microSD en el Raspberry Pi y enciéndelo.
3. Conecta tu Raspberry Pi a Internet, preferiblemente usando un cable Ethernet, para evitar confusiones durante la creación del punto de acceso Wi-Fi interno de IIAB.
   - Si no es posible usar un cable Ethernet, utiliza Wi-Fi (para conectar tu Raspberry Pi a Internet).
   - Si tu Raspberry Pi es "headless", averigua su dirección IP (e.j. en la red de tu hogar) para poder conectarte a él mediante SSH. Por lo general, es 192.168.0.x &mdash; Utiliza la guía oficial de Raspberry Pi ["Encuentra la dirección IP de tu Raspberry Pi [IIAB]"](https://www.raspberrypi.com/documentation/computers/remote-access.html#ip-address) o estos [consejos adicionales](https://www.raspberrypistarterkits.com/how-to/find-raspberry-pi-ip-address/).  (También puedes consultar las [instrucciones de Ubuntu](https://ubuntu.com/tutorials/how-to-install-ubuntu-on-your-raspberry-pi#4-boot-ubuntu-server) para determinar la dirección IP de la Raspberry).
4. Abre una Terminal en el Raspberry Pi, usando una pantalla conectada o una conexión remota (e.j. `ssh username@192.168.0.x`), para ejecutar estos comandos:
   1. Asegúrate de estar conectado a Internet. Para verificar, ejecuta: `ping mit.edu`
   2. Ejecuta lo siguiente para instalar IIAB: `curl iiab.io/install.txt | bash`
   3. ¡Sigue las instrucciones en pantalla cuidadosamente! Lee ["What services (IIAB apps) are suggested during installation?"](https://wiki.iiab.io/go/FAQ#What_services_%28IIAB_apps%29_are_suggested_during_installation%3F) si quieres saber más sobre (1) instalaciones de IIAB SMALL, (2) MEDIUM y (3) LARGE.
   4. La Raspberry Pi podría reiniciarse en los primeros minutos, después de aplicar actualizaciones del sistema y de seguridad.
   5. Ejecuta `sudo iiab` tantas veces como sea necesario, hasta que se complete. Puede tardar 15 minutos, o incluso una hora o más, dependiendo del CPU, el ancho de banda, el disco, la temperatura y cómo lo hayas configurado [/etc/iiab/local_vars.yml](https://wiki.iiab.io/go/FAQ#What_is_local_vars.yml_and_how_do_I_customize_it%3F)
   6. Finalmente, cuando veas "INTERNET-IN-A-BOX (IIAB) SOFTWARE INSTALL IS COMPLETE", fotografía las [instrucciones](https://github.com/iiab/iiab-factory/blob/1c68b2700ecf52ec4db06071cbc341e8753da483/iiab#L580-L607).  Ver también: [Encuentra la dirección IP de tu Raspberry Pi [IIAB]](https://www.raspberrypi.com/documentation/computers/remote-access.html#ip-address).
   7. Reinicia tu IIAB (Raspberry Pi).
5. Navegue a la dirección IP mencionada anteriormente de su IIAB (o intente `http://box.lan`). ¡Explora e [instala contenido](https://wiki.iiab.io/go/FAQ#How_do_I_customize_my_Internet-in-a-Box_home_page%3F) en su IIAB!

### Instalar IIAB en una laptop o PC antigua
<!--(or another Linux OS with a graphical desktop)-->

1. La mayoría de las laptops o PC de la última década deberían funcionar (verifica que su CPU sea x86_64, también conocida como amd64).
2. Instala el último [Ubuntu Desktop](https://ubuntu.com/tutorials/install-ubuntu-desktop), [Ubuntu Server](https://ubuntu.com/tutorials/install-ubuntu-server), [Linux Mint](https://linuxmint.com/download.php) o [Debian (amd64)](https://www.debian.org/download) <!-- https://www.debian.org/distrib/netinst --> en la laptop o PC.
3. Abre una Terminal en la laptop/PC para ejecutar estos comandos:
   1. Asegúrate de estar conectado a Internet. Para verificar, ejecuta: `ping mit.edu`
   2. Ejecuta lo siguiente para instalar IIAB: `curl iiab.io/install.txt | bash`
   3. ¡Sigue las instrucciones en pantalla cuidadosamente! Lee ["What services (IIAB apps) are suggested during installation?"](https://wiki.iiab.io/go/FAQ#What_services_%28IIAB_apps%29_are_suggested_during_installation%3F)  si quieres saber más sobre (1) instalaciones de IIAB SMALL, (2) MEDIUM y (3) LARGE.
   4. Tu laptop o PC podría reiniciarse en los primeros minutos, después de aplicar actualizaciones del sistema y de seguridad.
   5. Ejecuta `sudo iiab` tantas veces como sea necesario, hasta que se complete. Puede tardar 15 minutos, o incluso una hora o más, dependiendo del CPU, el ancho de banda, el disco y cómo lo hayas configurado [/etc/iiab/local_vars.yml](https://wiki.iiab.io/go/FAQ#What_is_local_vars.yml_and_how_do_I_customize_it%3F)
   6. Finalmente, cuando veas "INTERNET-IN-A-BOX (IIAB) SOFTWARE INSTALL IS COMPLETE", fotografía las [instrucciones](https://github.com/iiab/iiab-factory/blob/1c68b2700ecf52ec4db06071cbc341e8753da483/iiab#L580-L607).  Ver también: [Encuentra la dirección IP de tu Raspberry Pi [IIAB]](https://www.raspberrypi.com/documentation/computers/remote-access.html#ip-address) (incluso si tu IIAB no es una Raspberry Pi).
   7. Reinicia tu IIAB (laptop o PC).
4. Navegue a la dirección IP mencionada anteriormente de su IIAB (o intente `http://box.lan`). ¡Explora e [instala contenido](https://wiki.iiab.io/go/FAQ#How_do_I_customize_my_Internet-in-a-Box_home_page%3F) en su IIAB!

### Instalar IIAB en una Máquina Virtual

1. Ambos métodos de VM (máquina virtual) funcionan bien en Linux, Windows Pro y Mac: (en Windows Home, prueba VirtualBox)
   - **[Instala Multipass](https://multipass.run/install) para empezar rápidamente:**
     * Crear un Servidor Ubuntu 24.04 VM:
       * En Linux: Configura una VM básica, ejecutando `multipass launch -n box -c 2 -m 2G -d 25G`  _**O**_ si quieres que tu VM también obtenga una dirección IP como 192.168.0.x de tu router doméstico, ten cuidado con [canonical/multipass#2537](https://github.com/canonical/multipass/issues/2537#issuecomment-1112142981) y ejecuta estos 2 comandos como root ANTES de crear o lanzar la VM: `snap install lxd` luego `multipass set local.driver=lxd`. Si es así, confirma que la interfaz de puerta de enlace de tu PC es `enp1s0` ejecutando `multipass networks`, y finalmente crea la VM ejecutando: `multipass launch -n box -c 2 -m 2G -d 25G --network enp1s0`
       * En Windows Pro: Configura una VM básica, ejecutando `multipass launch -n box -c 2 -m 2G -d 25G` (conseguir que tu VM también tenga una dirección IP como 192.168.0.x desde tu router doméstico es complicado en Windows, pero si quieres intentarlo: ejecuta `multipass networks` y lee [canonical/multipass#2500](https://github.com/canonical/multipass/issues/2500#issuecomment-1083206182)) EN CUALQUIER CASO: Mantén la VM llamada `box` en Windows, ¡para simplificar tu vida! ¿Por qué? A partir de 2024, Multipass todavía [requiere](https://github.com/iiab/calibre-web/wiki#wrench-installation) que `/etc/hostname` (dentro de cualquier VM en Windows) no cambiar el nombre original de la VM ([#255](https://github.com/canonical/multipass/issues/255), [#3346](https://github.com/canonical/multipass/issues/3346)), de lo contrario, ¡la VM nunca podrá reiniciarse!
       * En Mac: Confirma que tu interfaz de puerta de enlace es `en0` (e.j. ejecutando `multipass networks`) y si es así, crea la VM ejecutando `multipass launch -n box -c 2 -m 2G -d 25G --network en0` (tu VM también debería obtener una dirección IP como 192.168.0.x de tu router doméstico).
     * Ejecuta `multipass shell box` para acceder a la VM que acabas de crear a través de la línea de comandos.
     * _¡Salta al Paso 2. a continuación!_
   - **O instala [VirtualBox](https://www.virtualbox.org/wiki/Downloads):**  <!-- una Opción Alternativa:** --><!-- * Antes de Octubre 2022, VirtualBox no funcionaba en Macs con chips M1 o M2. A partir de 2023, la advertencia de VirtualBox para M1 y M2 (o superiores) sigue vigente (pero posiblemente se pueda ignorar) --> <!--     * PRECAUCIÓN: Contenido como Wikipedia (todos los archivos ZIM) aún no funciona en Macs M1/M2/M3/M4, independientemente del producto de virtualización que utilices (Multipass, Parallels, VirtualBox, VMWare o UTM). Entra a [#3039](https://github.com/iiab/iiab/issues/3039) para más detalles. --> <!--     * _Finalmente, si también tienes una Raspberry Pi, una alternativa (evitando todos los demás pasos a continuación) es instalar directamente una [imagen preconstruida de IIAB](https://github.com/iiab/iiab/wiki/Raspberry-Pi-Images-~-Summary#iiab-images-for-raspberry-pi) en cualquier tarjeta microSD (en lugar de una máquina virtual) --> <!--     * ATENCIÓN: El inconveniente (similar al anterior) es que [Raspberry Pi Imager](https://www.raspberrypi.com/software/) puede que no funcione bien en Macs M1 o M2.  Ver [raspberrypi/rpi-imager#235](https://github.com/raspberrypi/rpi-imager/issues/235) para detalles, e.j. si es necesario, los Macs con chips M1/M2 pueden ejecutar el emulador [Rosetta 2](https://en.wikipedia.org/wiki/Rosetta_(software)#Rosetta_2).  (Si es así, puedes instalarlo ejecutando `softwareupdate --install-rosetta` en la línea de comandos de la Terminal de macOS, y luego intentar ejecutar Raspberry Pi Imager mediante emulación.) --> <!--     * Después [ejecuta Raspberry Pi Imager](https://github.com/iiab/iiab/wiki/Raspberry-Pi-Images-~-Installation#macos), como se describe en la [Documentación de IIAB](https://github.com/iiab/iiab/wiki/Raspberry-Pi-Images-~-Summary#iiab-images-for-raspberry-pi). Ver [raspberrypi/rpi-imager#235](https://github.com/raspberrypi/rpi-imager/issues/235) para más detalles. -->
     * Descarga e instala una Máquina Virtual (VM) que contenga una [versión muy reciente de Ubuntu, Debian, o Mint](https://github.com/iiab/iiab/wiki/IIAB-Platforms), e.j. desde el sitio web de [Imágenes de Linux](https://www.linuxvmimages.com/).  O crea tu propia VM instalando de nuevo un sistema operativo apropiado, recordando:
       - Utiliza VirtualBox para configurar la Red de la VM > Adaptador 1 > Habilitar Adaptador de Red > **Conectado a: Adaptador Puenteado**, para que otros dispositivos en tu hogar u oficina puedan navegar por este IIAB (como paso final a continuación).
       - Utiliza VirtualBox para configurar el Sistema de la VM > Procesador > **Procesador(es): 2** si deseas que tu VM se reinicie de manera más confiable.
       - En Mac: Puede que tengas que abrir Preferencias del Sistema > Seguridad y Privacidad > hacer clic en el candado para permitir la instalación de VirtualBox. Sigue las instrucciones en pantalla para actualizar los privilegios de la aplicación durante la instalación.
     * Utiliza VirtualBox para encender (iniciar) la VM.
2. En la línea de comandos de la VM en ejecución (abre una Terminal si es necesario) ejecuta estos comandos:
   1. Asegúrate de estar en línea. Para verificar, ejecuta: `ping mit.edu`
   2. Ejecuta esto para instalar IIAB: `curl iiab.io/install.txt | bash`
   3. ¡Sigue las instrucciones en pantalla cuidadosamente! Lee ["¿Qué servicios (aplicaciones de IIAB) se sugieren durante la instalación?"](https://wiki.iiab.io/go/FAQ#What_services_%28IIAB_apps%29_are_suggested_during_installation%3F) si quieres saber más sobre (1) instalaciones de IIAB SMALL, (2) MEDIUM y (3) LARGE.
   4. Es posible que la VM se reinicie en los primeros minutos después de aplicar las actualizaciones del sistema y de seguridad.
   5. Ejecuta `sudo iiab` tantas veces como sea necesario, hasta que se complete. Puede tardar 15 minutos o más de una hora, dependiendo de la CPU/ancho de banda/disco y de cómo haya configurado [/etc/iiab/local_vars.yml](https://wiki.iiab.io/go/FAQ#What_is_local_vars.yml_and_how_do_I_customize_it%3F)
   6. Finalmente, cuando vea "INTERNET-IN-A-BOX (IIAB) SOFTWARE INSTALL IS COMPLETE", fotografíe las [instrucciones](https://github.com/iiab/iiab-factory/blob/1c68b2700ecf52ec4db06071cbc341e8753da483/iiab#L580-L607). Consulte también: [Encuentre la dirección IP de su Raspberry Pi [IIAB]](https://www.raspberrypi.com/documentation/computers/remote-access.html#ip-address) (incluso si su IIAB no es una Raspberry Pi)
   7. Reinicia tu IIAB (VM).
3. Navegue a la dirección IP mencionada anteriormente de su IIAB (o intente `http://box.lan`). ¡Explora e [instala contenido](https://wiki.iiab.io/go/FAQ#How_do_I_customize_my_Internet-in-a-Box_home_page%3F) en su IIAB!

## :female_detective: Comprendiendo Ansible

IIAB utiliza [Ansible](https://wiki.iiab.io/go/FAQ#What_is_Ansible_and_what_version_should_I_use%3F) ([ES](https://ualmtorres.github.io/CursoAnsible/tutorial)) para instalar y configurar todos los paquetes de software. Ansible utiliza [playbooks](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks.html) (a partir de ahora los llamaremos [roles](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_reuse_roles.html)) como archivos de instrucciones legibles por humanos, en formato [YAML](https://yaml.org/). Un ejemplo de rol de IIAB es `1-prep` (Etapa 1) aquí:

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

 Haz clic en las 10 Etapas y el rol de red de arriba para obtener descripciones de sus propósitos específicos.

En resumen, Ansible [recopila información del sistema](https://github.com/iiab/iiab/blob/master/scripts/local_facts.fact) (utilizando [facts](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_vars_facts.html)) de Ansible, para establecer variables de Ansible, que guían el proceso de instalación de software de IIAB. La ejecución sigue una secuencia de pasos en cascada:

1. El script bash [./iiab-install](https://github.com/iiab/iiab/blob/master/iiab-install) (en /opt/iiab/iiab) utiliza Ansible para ejecutar [/opt/iiab/iiab/iiab-stages.yml](https://github.com/iiab/iiab/blob/master/iiab-stages.yml)

2. `iiab-stages.yml` llama a 9+ etapas (estos son los directorios numerados anteriores, en [/opt/iiab/iiab/roles](https://github.com/iiab/iiab/tree/master/roles)) y luego el rol de red.Evita repetir las 9 etapas principales de instalación (en caso de problemas de Internet, etc.) utilizando un contador en ("STAGE") `/etc/iiab/iiab.env` (Aparte: la [network](https://github.com/iiab/iiab/tree/master/roles/network) el rol también se puede ejecutar más tarde usando [./iiab-network](https://github.com/iiab/iiab/blob/master/iiab-network))

3. Cada etapa tiene un `<role>/tasks/main.yml` <!--(formerly &lt;role&gt;/meta/main.yml)--> para invocar todos los roles y tareas necesarios.

Por favor, consulte las páginas de [Arquitectura de IIAB](https://github.com/iiab/iiab/wiki/IIAB-Architecture) y [Variables de IIAB]( https://github.com/iiab/iiab/wiki/IIAB-Variables) para más detalles.

Por favor, también revise "¿Qué es Ansible y qué versión debería usar?" en las [Preguntas Frecuentes](https://wiki.iiab.io/go/FAQ).

Para conocer más detalles sobre cómo IIAB instala la última versión de Ansible, consulte: [/opt/iiab/iiab/scripts/ansible](https://github.com/iiab/iiab/blob/master/scripts/ansible)

## :technologist: Compartir Pantalla de Bajo Ancho de Banda

¡La colaboración en vivo con países en vías de desarrollo a través de conexiones con bajo ancho de banda es posible!

Todos podrán escribir simultáneamente en la misma [Terminal Linux (command-line interface)](https://www.linuxjournal.com/content/linux-command-line-interface-introduction-guide).

Instrucciones:

1. Invita personas a [ssh](https://www.baeldung.com/cs/ssh-intro) tu Internet-in-a-Box (IIAB).
   i. Para simplificarlo, pide a cada persona iniciar sesión en la misma cuenta, e.j. username [iiab-admin](https://github.com/iiab/iiab/tree/master/roles/iiab-admin#readme).
   ii. Puedes recordar a todos los que ya han iniciado sesión en tu IIAB, ejecutando:<br>`sudo wall "¡Hola a todos! Recuerden iniciar sesión como username iiab-admin"`
2. El [comando screen](https://linuxize.com/post/how-to-use-linux-screen/) debería estar ya instalado. Pero si no es así, ejecuta: `sudo apt install screen` 
   - Más tarde podrías considerar las características más avanzadas de [tmux](https://www.hamvocke.com/blog/a-quick-and-easy-guide-to-tmux/) y/o [byobu](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-byobu-for-terminal-management-on-ubuntu-16-04.amp).
3. Ejecuta `screen -ls` para ver si alguien más ya ha iniciado una sesión de pantalla:
   - Si ves "There is a screen on:", entonces ejecuta `screen -x` para unirte a una sesión de pantalla preexistente.
   - Si NO ves "There is a screen on:", entonces eres la primera persona en llegar, así que ejecuta `screen` para iniciar una sesión de pantalla para todos.
4. ¡Todos los que estén conectados ahora pueden escribir y ejecutar comandos juntos!
5. Escribe **Ctrl-a ?** para obtener ayuda.
Si deseas la [compleción de tabulador](https://en.wikipedia.org/wiki/Command-line_completion) durante futuras sesiones de pantalla, ejecuta: `echo "defshell -bash" >> ~/.screenrc` 

6. Si quieres terminar la sesión para todos, escribe: `exit`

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
