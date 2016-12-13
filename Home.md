# Práctica:
Implementación de LTSP (Linux Terminal Server Project).

### Integrantes:
•       Álvaro Azael Rodríguez Rodríguez<br>
•       Sheldon Alexis Casillas Plascencia<br>
•       Eduardo Almeida Grover<br>
•       Jorge Alberto Ramos Carrillo<br>

### Objetivo:
Poder implementar un LTSP utilizando Ubuntu, así como los paquetes que este nos proporciona.

### Competencias a desarrollar:
•       Disposición en manejo de herramientas y comandos básicos en Linux.<br>
•	Aptitudes en el diseño y gestión de entornos utilizados en la industria.<br>
•	Capacidad de manipulación de múltiples servicios en Linux.<br>
•	Manejo de varios instrumentos de los sistemas operativos más utilizados en entornos laborales, como: Windows, Mac OS, y Linux.<br>
•	Habilidades en la generación de mecanismos para tareas básicas, sin apoyo en software de terceros.<br>
•	Práctica de los conocimientos adquiridos a través de tecnologías de la información.<br>

### Fundamento teórico o Introducción:
Dado que en el mundo laboral es solicitado el uso de computadoras con mayor capacidad cada día, se han buscado maneras en las que se puedan optimizar los costos de estas mismas sin bajar su capacidad de procesamiento.<br>
Una de estas opciones es la implementación de un servidor con gran capacidad, tanto en procesamiento como almacenamiento. Además del manejo software bajo licencia no privativa, para que el costo baje todavía más al no usar licencias para los software complementarios (terceros), mantenimiento e incluso problemas de seguridad.<br>
Lo que se busca en esta documentación es la fácil implementación de este tipo de sistemas.

### Lugar de la practica:
Posgrados no. 10

### Equipo y/o material a utilizar:
•       Aula de práctica.<br>
•	1 servidor (laptop).<br>
•	3 terminales (laptop).<br>
•	1 Switch.<br>
•	4 cables Ethernet.<br>
•	Ubuntu 14.04 LTS.<br>
•	LTSP server.<br>

### Procedimiento:
•	Instalar en el servidor Ubuntu 14.04 LTS, si se desea, se puede usar la instalación con la configuración defaul.<br>
•	Crear un usuario administrador, y los usuarios standar de acuerdo al número de terminales que se necesiten implementar.<br>
•	Abrir la terminal y entrar en modo raíz: 
sudo su<br>
•	Instalar los paquetes para poder implementar el servidor: 
apt-get install ltsp-sever-standalone openshh-server<br>
•	Guardamos la imagen, y configuramos introduciendo nuestra IP en el apartado “TFTP_ADDRESS” del archivo para que las terminales la puedan utilizar: 
gedit /etc/default/tftpd-hpa<br>
•	 Descargamos la imagen para el uso en las terminales:
ltsp-build-client<br>
•	Agregamos las direcciones para la implementación de las terminales, cómo: address, netmask, broadcast, gateway, dns-nameservers. Toda esta información la podemos obtener con el comando ifconfig:
gedit /etc/network/interfaces<br>
•	Modificamos la última línea del archivo de “False” a “True” para poder dar permisos de transferencia por medio de la tarjeta Ethernet:
gedit /etc/NetworkManager/NetworkManager.conf <br>
•	Configuramos el “dhcpd” para poder asignar rangos entre la cantidad mínima y máxima de terminales, además de ingresar los datos correspondientes (ya vistos en el comando ifconfig):
gedit /etc/default/dhcpd.conf<br>
•	Ingresamos la interfaz a utilizar en el servidor (conexión Ethernet). Si se tiene una, unicamente ingresaremos “eth0”, si se tienen mas, el último dígito se irá incrementando:
gedit /etc/default/isc-dhcp.server<br>
•	Reiniciamos el servidor con el comando: shutdown –r now<br>
•	Conectamos el cable Ethernet del servidor al switch, y del switch a las demás terminales.<br>
•	Configuramos todas las BIOS de todas las termianles para que inicien el sistema operativo con la terjeta de red, en lugar el disco duro, como lo hace de forma habitual.<br>

### NUEVAS IDEAS PROPUESTAS A PARTIR DE ESTA PRÁCTICA:
1-	¿En qué casos se puede implementar un LTSP?
R= Para instituciones públicas, privadas, educativas y empresas que necesiten optimizar costos  en el uso de computadoras con poca capacidad u obsoletas. Unicamente se haría la inversión de un servidor con de alto rendimiento.

2-	¿Cada cuando se necesitaría dar mantenimiento al servidor?
R= Se le daría un mantenimiento de software cada ciertos meses, al igual que con otros sistemas. 

3-	¿Cuál es la ventaja en el uso de este sistema?
R= La ventaja es el costo de implementación frente a otros sistemas de licencia privativa.


### ACTIVIDAD FINAL:
•	Dar debaja tarjeta Ethernet: Ifdown eth0<br>
•	Dar de baja tarjeta Wi-Fi: stop network manager<br>
•	Dar de baja sensor Bluetooth: rfkill unlock Bluetooth<br>
•	Cambiar la velocidad de tranerencia de la tarjeta Ethernet: ethtool 10-100 speed
