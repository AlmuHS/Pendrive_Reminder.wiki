- Esta aplicación usa polkit para controlar el apagado del sistema. Polkit solo controla los eventos lanzados desde un entorno de escritorio. Esto tiene las siguientes consecuencias: 

    - Los comandos `shutdown`, `halt`, `poweroff` y similares no estarán restringidos, y apagarán el sistema con total normalidad, aunque haya un pendrive conectado
    
   - Si el usuario utiliza un gestor de ventanas simple, en vez de un entorno de escritorio completo, la aplicación no funcionará

- Udev solo puede detectar la conexión del pendrive si esta se produce DESPUÉS del inicio de sesión 