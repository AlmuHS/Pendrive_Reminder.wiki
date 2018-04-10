- **Descarga**

   Para obtener la herramienta, podemos descargarla de la sección de [RELEASES](https://github.com/AlmuHS/Pendrive_Reminder/releases), que contiene las últimas versiones publicadas de la misma.

   También podemos clonar el repositorio con 

    `git clone https://github.com/AlmuHS/Pendrive_Reminder.git`

- **Instalación de dependencias**

   Una vez descargada la aplicación, debemos instalar las dependencias necesarias. Estas son:
   - polkit
   - udev
   - libnotify
   - cron (solo si la versión de Polkit es < 0.106)
   - dbus
   - Python 3
     - python-dbus
     - pygobject
   - at

   Aquí podéis encontrar los comandos a ejecutar en diferentes distribuciones:

   [Instalación](https://github.com/AlmuHS/Pendrive_Reminder#instalaci%C3%B3n)

   Tras la instalación de `at`, puede ser necesario iniciar el servicio manualmente.
   Se puede iniciar con el siguiente comando:

      sudo service atd start

- **Instalación de la herramienta**

   Para instalar la herramienta, simplemente hay que entrar al directorio del proyecto, y ejecutar el script `installer.sh`, como root.

       sudo ./installer.sh

La herramienta instalada funcionará inmediatamente. No es necesario reinicio, ni cierre de sesión.
Tampoco es necesario ejecutar ningún programa para iniciarla.