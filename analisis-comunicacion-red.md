# Informe de incidente de ciberseguridad: Análisis de la interrupción de la red
**Módulo 3:** Conectar y proteger: Redes y seguridad *(Google Cybersecurity Certificate)*

---

## Section 1: Identify the type of attack that may have caused this network interruption

* **One potential explanation for the website's connection timeout error message is:**  
  El servidor web está experimentando una saturación de recursos y agotamiento de su tabla de conexiones debido a un flujo masivo de solicitudes incompletas, lo que impide responder a los usuarios legítimos (*Connection Timeout*).

* **The logs show that:**  
  Se observa un tráfico inusual proveniente de la dirección IP de origen (`Source IP`) **203.0.113.0** hacia el servidor con IP de destino (`Destination IP`) **192.0.2.1** a través del **puerto 443** (HTTPS/aplicación web de la agencia de viajes). Utilizando el protocolo **TCP**, se registran múltiples solicitudes de inicio de conexión (`SYN`) de forma repetitiva sin llegar a completar el proceso del *three-way handshake* (`SYN` -> `SYN-ACK` -> `ACK`), dejando las sesiones abiertas antes de acceder a la página HTML.

* **This event could be:**  
  Un **Ataque de Denegación de Servicio (DoS)** mediante la técnica de **Inundación SYN (*SYN Flood Attack*)**.

---

## Section 2: Explain how the attack is causing the website to malfunction

### TCP Three-Way Handshake Process
When website visitors try to establish a connection with the web server, a three-way handshake occurs using the TCP protocol:

1. **SYN (Synchronize):** El cliente (IP de origen) envía un paquete `SYN` al servidor (IP de destino) para solicitar el inicio de una sesión de comunicación.
2. **SYN-ACK (Synchronize-Acknowledge):** El servidor recibe la petición, reserva recursos en memoria para la conexión y responde con un paquete `SYN-ACK` confirmando que está escuchando y listo.
3. **ACK (Acknowledge):** El cliente responde con un paquete `ACK` final para confirmar la recepción, estableciendo así la conexión y dando acceso a la aplicación web (HTML).

---

### Impact of the Attack on the Server

* **Explain what happens when a malicious actor sends a large number of SYN packets all at once:**  
  El actor malicioso envía ráfagas masivas de paquetes `SYN` desde la IP de origen (`203.0.113.0`) hacia el servidor, pero ignora deliberadamente las respuestas `SYN-ACK` del servidor y nunca envía el paquete `ACK` final. Esto provoca un ataque **DoS (*Denial of Service*)** que consume la capacidad de procesamiento y memoria del servidor.

* **Explain what the logs indicate and how that affects the server:**  
  Los registros (*logs*) evidencian múltiples conexiones "semiabiertas" (*half-open connections*) en estado de espera (`SYN_RECV`). Al mantener ocupadas todas las ranuras de conexión disponibles en el puerto 443, el servidor colapsa y bloquea el *three-way handshake* de los clientes legítimos, provocando la caída o inaccesibilidad del sitio web.

---

##  Recommended Mitigations *(Bonus Técnico)*
Para mitigar este tipo de incidentes en la infraestructura de red, se recomienda:
1. **Implementar *SYN Cookies*:** Permitir que el servidor no asigne recursos de memoria hasta recibir el `ACK` final.
2. **Configurar reglas de Firewall / IPS:** Bloquear o limitar la tasa de peticiones (*Rate Limiting*) provenientes de la IP sospechosa (`203.0.113.0`).
3. **Reducir el tiempo de espera (*SYN Timeout*):** Liberar más rápido las conexiones semiabiertas.

---
[← Volver al Portafolio](./README.md)
