En Debian es posible instalar la versión 0.114 de polkit, la cual nos permitirá acceder a todas las funcionalidades de Pendrive Reminder.

Para instalarlo, debemos acudir al repositorio `experimental` de Debian. 

Seguiremos los siguientes pasos:

1. Añadimos el repositorio al sources.list. Debemos añadir esta línea al fichero `/etc/apt/sources.list`
            
       deb http://deb.debian.org/debian experimental main
2. Actualizamos el índice de repositorios

       apt update

**NOTA IMPORTANTE**: NO EJECUTAR `apt upgrade`

3. Instalamos el paquete `policykit-1` desde el repositorio experimental

       apt -t experimental install policykit-1
4. Reiniciamos el sistema
5. Comprobamos que la nueva versión se ha instalado correctamente

       pkaction --version

   Debería aparecer la versión 0.114
6. Eliminamos el repositorio experimental, para evitar conflictos. 
   
   Volvemos al fichero `/etc/apt/sources.list`, y eliminamos la línea:

       deb http://deb.debian.org/debian experimental main


Con esto ya tendremos la versión 0.114 instalada en Debian. Si queremos activar todas las funcionalidades de Pendrive Reminder para esta versión de polkit, solo tenemos que irnos al directorio de instalación, y reinstalar la herramienta con:

    sudo ./uninstaller.sh
    sudo ./installer.sh
