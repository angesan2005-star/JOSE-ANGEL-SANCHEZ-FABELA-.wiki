# 🛡️ Seguridad: Física y Lógica

Este repositorio contiene la información esencial sobre cómo proteger la infraestructura de red y los datos que viajan a través de ella. Para un estudiante de protocolos, es vital entender que la seguridad no es solo un password, sino también el estado físico del cable y el router.

---

## 1. Seguridad Física (El Hardware)
La seguridad física se encarga de proteger los activos tangibles. Si alguien puede tocar el equipo, puede comprometer la red.

### A. Control de Acceso y Vigilancia
Consiste en evitar que personas no autorizadas entren al site o cuarto de servidores.
* **Medidas Comunes:** Cámaras de seguridad, puertas reforzadas, candados en los racks y lectores de huella o tarjetas.
* **Importancia:** Evita que un intruso conecte una laptop directamente al switch o desconecte cables críticos.



### B. Protección del Entorno (Soporte)
Los equipos de red necesitan condiciones ideales para que los protocolos no fallen.
* **Energía (UPS/No-Break):** Proporciona energía limpia y de respaldo. Un apagón puede corromper los archivos de configuración de un router.
* **Climatización:** Los equipos de comunicación fallan si se calientan. Mantener el cuarto frío es vital para la disponibilidad.



---

## 2. Seguridad Lógica (Los Datos y Software)
Es la protección aplicada a la información y al acceso virtual a los dispositivos de red.

### A. Autenticación y Control de Acceso
Asegurar que el usuario es quien dice ser antes de darle paso a la red.
* **Doble Factor (2FA):** No basta con la clave; se requiere un código extra (token o SMS).
* **Privilegios:** No todos los usuarios deben tener acceso a la configuración de los protocolos de red.



### B. Protección en el Transporte (Cifrado)
Aquí es donde los protocolos de comunicación se vuelven seguros.
* **Cifrado (Encriptación):** Proceso de ocultar el mensaje para que solo el emisor y el receptor lo entiendan.
* **Firewalls:** Filtros que analizan los paquetes de datos y bloquean el tráfico sospechoso.



---

## 3. Comparativa: Física vs Lógica

| Característica | Seguridad Física | Seguridad Lógica |
| :--- | :--- | :--- |
| **¿Qué protege?** | Cables, Routers, Servidores. | Datos, Contraseñas, Señales. |
| **Amenaza Principal** | Robos, Incendios, Inundaciones. | Hackers, Virus, Robo de datos. |
| **Herramienta** | Llaves, Cámaras, UPS. | Firewalls, Antivirus, Cifrado. |
| **En Redes** | Canaletas para proteger el cable. | Protocolos seguros (HTTPS). |
| **Ejemplo** | Cerrar con llave el rack. | Poner una clave al Wi-Fi. |

---

## 4. Protocolos Seguros vs. Inseguros

| Protocolo Inseguro | Protocolo Seguro | ¿Por qué es mejor? |
| :--- | :--- | :--- |
| HTTP (Web) | **HTTPS** | El mensaje viaja cifrado con SSL/TLS. |
| Telnet (Gestión) | **SSH** | SSH cifra la sesión; Telnet envía claves en texto plano. |
| FTP (Archivos) | **SFTP** | Todo el canal de envío está protegido de intrusos. |



---

## 5. Glosario
* **Backups:** Copias de seguridad de los datos (Lógica).
* **Biometría:** Uso de huella o rostro para entrar (Física).
* **Sniffing:** Técnica para espiar datos en la red (Amenaza Lógica).
* **Rack:** Gabinete donde se guardan los equipos (Física).