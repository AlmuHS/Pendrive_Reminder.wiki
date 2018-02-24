La aplicación, de forma interna, realiza lo siguiente:

1. Al conectar el pendrive (o cualquier otro dispositivo de almacenamiento USB), una regla udev lanza el script [`usbdevinserted.sh`](https://github.com/AlmuHS/Pendrive_Reminder/blob/master/aux_scripts/usbdevinserted.sh). Este script escribe el identificador del pendrive en un fichero testigo, ubicado en /tmp/usbdevinfo, creándolo en caso de no existir.

    Este fichero testigo nos servirá para saber si existe algún pendrive conectado en el equipo. 
    Si, posteriormente, se conecta otro dispositivo de almacenamiento USB, su identificador se añadirá a dicho fichero testigo.


2. Al desconectar cualquier dispositivo USB, una segunda regla udev lanza el script [`usbdevgone.sh`](https://github.com/AlmuHS/Pendrive_Reminder/blob/master/aux_scripts/usbdevgone.sh). Este script busca el identificador del dispositivo dentro del fichero testigo y, en caso de existir, lo borra. Si, después de borrar el identificador, el fichero testigo se queda vacío, borra el fichero.

3. Si el usuario pulsa el botón de apagar mientras el pendrive está conectado, una regla polkit bloqueará el apagado.
Para conseguir esto, se procederá de dos maneras diferentes, según la versión de polkit existente en el sistema:

    - Si la versión de polkit es igual o posterior a la 0.106, el instalador añadirá una fichero de reglas en formato javascript, al directorio de polkit. La función asociada a dicha regla polkit llamará a un script, que indicará si el fichero testigo existe en el sistema. Si el script indica que el fichero existe, se enviará una notificación el usuario (en desarrollo) y se deniegará el apagado. En caso contrario, se autorizará el apagado

    - Si la versión de polkit es menor a la 0.106, serán los propios scripts `usbdevinserted.sh` y `usbdevgone.sh` los que añadirán o eliminarán un fichero de autorización (en formato pkla) en el directorio de polkit. El script `usbdevinserted.sh`, al conectarse un pendrive, comprobará si ese fichero de autorización existe y, en caso contrario, lo añadirá para activar el bloqueo. El script `usbdevgone.sh`, al desconectarse un dispositivo usb, en caso de haberse borrado el fichero testigo, eliminará el fichero de autorización para desactivar el bloqueo  

4. Al desconectar el pendrive, la opción de "apagar" volverá al menú de apagado
