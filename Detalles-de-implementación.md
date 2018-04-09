- **Notificaciones**

   Las notificaciones de escritorio requieren ser solicitadas desde el mismo usuario a quien se quiere mostrar.
   Además, necesitan tener acceso a la variable `$DISPLAY`, que indica la pantalla donde se quiere mostrar.

   Para solventar esto, en Pendrive Reminder hemos seguido varias estrategias:

   - **Obteniendo lista de usuarios**

       Dado que no sabemos el usuario activo, enviaremos a notificación a cada usuario que tenga una sesión gráfica activa.

       Para obtener la lista de usuarios, utilizamos el comando `who`, que nos devuelve la lista de usuarios activos en el sistema. Además, si el usuario tiene iniciada una sesión gráfica en Xorg, la salida del comando nos indicará la pantalla utilizada por dicho usuario.

       De esta forma, podemos obtener la lista de usuarios con una sesión gráfica iniciada, junto a la pantalla utilizada, mediante expresiones regulares:

       En nuestro caso, usaremos el siguiente comando, que combina diferentes expresiones regulares:
   
     `userdisplay=$(who | gawk '/\(:[[:digit:]](\.[[:digit:]])?\)/ { print $1 ";" substr($NF, 2, length($NF)-2) }' | uniq)`

       Esta expresión nos dará la relación de usuarios y grupos en un formato similar al csv, con la forma:

       `usuario;pantalla`

       Pero, si usamos Wayland, el comando `who` no nos indicará la pantalla utilizada por el usuario. En este caso, simplemente extraeremos el nombre del usuario y le asociaremos la pantalla `":0"`, mediante este comando:

      `userdisplay="$(who | cut -d " " -f 1 | uniq);:0"`

       Una vez obtenida la relación de usuarios y pantallas, solo tendremos que recorrer la lista y, por cada elemento, filtrar el campo que nos interese, mediante el comando `cut`


   - **Mostrando notificaciones desde udev**

      Para mostrar las notificaciones desde udev, exportamos la variable `$DISPLAY` con el número de pantalla extraída anteriormente.
      Una vez exportado ese dato a la terminal, usamos el comando `notify-send`, el cual será ejecutado por cada usuario usando el comando `su [usuario] -c`

     La secuencia de comandos resultante será similar a esta:

          for element in $userdisplay
	      do			
		    #get username		
		    user=$(echo $element | cut -d ";" -f 1)
		
		    #get display active of this user		
		    export DISPLAY=$(echo $element | cut -d ";" -f 2)
		
		    #Send notification to user
		    su $user -c 'notify-send [mensaje]'
          done
      
    - **Mostrando notificaciones desde polkit**
      
      polkit ejecuta los scripts con un usuario limitado llamado `polkitd`. Este usuario no tiene capacidad de ejecutar comandos como otro usuario diferente al suyo.

      Por esta razón, no podemos mostrar las notificaciones con `notify-send` directamente, como hacemos con udev.
      Para resolver esto, vamos a utilizar DBus. 

      DBus es otro subsistema de GNU/Linux, que permite establecer canales de comunicación entre diferentes procesos.
      En nuestro caso lo utilizaremos para envíar una señal, desde un script lanzado por polkit, a una aplicación cliente lanzada por el usuario que, al recibirla, mostrará la notificación por pantalla.

      DBus tiene dos tipos de canales: "session", para conectar procesos de la misma sesión de usuario; y "system", para conectar procesos a nivel de sistema. En nuestro caso, el script de polkit se ejecuta desde fuera de la sesión de usuario, así que nuestro canal será de tipo "system"

      Para lanzar la señal usaremos el comando `dbus-send`, con el cual enviaremos la señal por un canal de sistema llamado `org.preminder`, el cual será escuchando por el cliente. 

      

      El comando resultante será:

      `dbus-send --system /org/preminder org.preminder.App`
    
