- Esta aplicación usa polkit para controlar el apagado del sistema. Polkit solo controla los eventos lanzados desde un entorno de escritorio y con un gestor de sesiones. Esto tiene las siguientes consecuencias: 

    - Los comandos `shutdown`, `halt`, `poweroff` y similares no estarán restringidos, y apagarán el sistema con total normalidad, aunque haya un pendrive conectado
    
   - Si el usuario utiliza un gestor de ventanas simple, en vez de un entorno de escritorio completo, la aplicación no funcionará
   - Si el usuario inicia el entorno de escritorio con `startx`, la aplicación no funcionará

- Udev solo puede detectar la conexión del pendrive si esta se produce DESPUÉS del inicio de sesión 
- La notificación al abrir el menú de apagado. solo está disponible en aquellas distribuciones con versión de polkit >= 0.106