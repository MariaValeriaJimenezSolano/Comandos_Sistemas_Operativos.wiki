Bitácora de comandos para la clase de Sistemas Operativos

 - María Valeria Jiménez Solano

## UBUNTU:

| **Comando**      | Descripción                                   | Ejemplo de uso |
|     :---:        |    :---:                                      |       :---:    |
| sudo apt update  | Da permisos de administrador                  | v              | 
| sudo apt upgrade | Actualizaciones de seguridad de Ubuntu (es el equivalente a Windows updates) | v                | 
| sudo apt install | Permite instalar una aplicación en el sistema | sudo apt install neofetch obs-studio^C: instala el programa de OBS Studio para grabar videos y streamings en la pc | 
| sudo ap          | Hace un display de las posibles opciones de comandos | Si no se recuerda el comando que se desea ejecutar | 
| clear            | Limpia la pantalla de todos los comandos que se han ejecutado anteriormente | Se puede usar en el caso de necesitar más espacio para seguir navegando en la terminal | 
| Ctrl + C         | Cancela el comando que se está corriendo en ese momento | Si se corrió un proceso no deseado | 
| Sudo apt search  | Buscar un paquete del repositorio de Ubuntu   | Sudo apt search neofetch: busca este paquete en específico | 
| sudo rm -RF      | Borra archivos                                | v               | 
| ls               | Muestra el contenido de las carpetas (requiere de instalación antes de correrlo) | ls -Personal: muestra los archivos y carpetas dentro del folder de Personal | 
| top              | Muestra una lista de procesos en tiempo real  | Si se desean consultar absolutamente todos los procesos de la computadora, mostrando características como qué tanta memoria ocupan |
| htop             | Misma funcionalidad que top, solamente que con una interfaz más agradable al usuario (requiere de instalación antes de correrlo)               | v                |
| ps -aux          | Muestra la lista de procesos que están corriendo | ps -aux: 54178 Firefox |
| sudo kill -9 xxxx | Detiene un proceso en específico, se debe de sustituir las x por el ID del proceso, el cual se extrae del comando anterior            | sudo kill -9 54178: cierra Firefox |
| pstree           | Muestra un árbol de procesos                  | todos los descendientes de un proceso particular. El programa deja claro desde un principio que proceso es el primario y cuales son los secundarios. Esto evita buscar las relaciones entre los diversos procesos de manera manual.              |  
| **Otros comandos**      | **Descripción**                                  | **Ejemplo de uso** |
| Tomar instantánea  | Guarda las configuraciones del estado de la computadora en ese preciso momento                 | Backup de las configuraciones el equipo              |  
| Restaurar el estado actual | Aplica las configuraciones que se guardaron el comando anterior | Si se realizó un cambio indeseado y es necesario devolver el equipo a su estado previo |  













