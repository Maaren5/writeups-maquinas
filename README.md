Meow es una máquina Linux de nivel principiante de HackTheBox. A continuación propongo una solución paso a paso para conseguir todas las flags.  

**Preparación**  
Antes de nada, tenemos que conectarnos a la red de máquinas de HTB con openvpn.  
sudo openvpn –config <archivo.ovpn>

Para comprobar que efectivamente estamos en la red, hacemos ping a la máquina.  
ping -c 1 <IP de la máquina>  
y vemos si nos devuelve el ICMP Response.

## Resolución
El primer paso, como siempre, es hacer un escaneo de puertos abiertos, versiones de los servicios que están corriendo y sistema operativo con nmap.  
sudo nmap -sT -sV -O -T5 10.129.1.17 -o scan.txt  
sT: escaneo TCP básico  
sV: detección de versiones  
O: detección del SO  
T0 - T5: velocidad y agresividad del escaneo.  
  
El resultado del escaneo nos devuelve lo siguiente (empleamos el comando batcat en lugar de cat para colorear el texto)

<img width="714" height="393" alt="image" src="https://github.com/user-attachments/assets/e7c2f8b8-3503-43e9-bea4-86e27be6d908" />
  
Vemos que es una máquina Linux con el puerto 23/tcp abierto y ejecutando el servicio Telnet. Telnet es un protocolo para conectarse y administrar equipos remotamente mediante línea de comandos. Esto de por sí ya es un indicador de inseguridad grave, ya que Telnet no encripta la información y puede transmitir datos y credenciales en texto plano. Telnet está obsoleto y se debería usar su sucesor, SSH (Secure Shell) en su lugar.


Vamos a probar a conectarnos al servicio Telnet con el comando homónimo y vemos que nos salta un login.

<img width="470" height="200" alt="image" src="https://github.com/user-attachments/assets/60e2c710-7dd7-4b0d-beaa-b4afd567f3af" />


Podríamos probar con algunas credenciales por defecto típicas: user, admin, root…
Al probar con el usuario root conseguimos acceso de administrador (el usuario root en Linux) directamente en la máquina, sin pedirnos la contraseña. Al ser root, tenemos control total del sistema, por lo que no queda nada por hacer.
Hacemos un ls en el directorio /root y encontramos la flag.

<img width="358" height="159" alt="image" src="https://github.com/user-attachments/assets/58895b31-8a23-47a7-90e5-1898d8d6ec8f" />

    
_Comandos utilizados: nmap, telnet, ping, batcat, openvpn  
Servicios: Telnet  
Vulnerabilidades explotadas: credenciales por defecto_
