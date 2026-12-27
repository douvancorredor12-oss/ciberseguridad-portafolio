#  Informe de incidente de seguridad: endurecimiento del sistema operativo y compromiso web
**Módulo 3:** Conectar y proteger: Redes y seguridad *(Google Cybersecurity Certificate)*  
**Actividad:** Aplicar técnicas de endurecimiento del sistema operativo (*Apply OS hardening techniques*)

---

## Section 1: Identify the network protocol involved in the incident

* **Primary Protocol Involved:** **Hypertext Transfer Protocol (HTTP)** (Capa de Aplicación).
* **Technical Justification:**  
  Aunque el protocolo **DNS** participa inicialmente resolviendo la dirección IP del dominio `yummyrecipesforme.com`, el incidente ocurre sobre **HTTP**. Al inspeccionar los registros de tráfico con `tcpdump`, se evidencia que la comunicación con el servidor web, la ejecución del código JavaScript inyectado en el código fuente y la transferencia del archivo malicioso hacia los equipos de los usuarios se realizaron a través de tráfico **HTTP**.

---

##  Section 2: Document the incident

### 1. Contexto e Impacto Inicial
Varios clientes reportaron al servicio de asistencia de `yummyrecipesforme.com` que, al visitar la página, el sitio les solicitó descargar y ejecutar un archivo para acceder a recetas gratuitas (disfrazado como actualización de navegador). Tras ejecutarlo, sus equipos comenzaron a funcionar con lentitud. Paralelamente, el propietario del sitio descubrió que había perdido el acceso a su cuenta administrativa.

### 2. Análisis Técnico (Sandbox & `tcpdump`)
* Se aisló la investigación utilizando un **entorno *sandbox*** para evitar comprometer la red corporativa y se capturó el tráfico con **`tcpdump`**.
* Los registros mostraron que el navegador realizó una petición **DNS** legítima obteniendo la IP correcta de `yummyrecipesforme.com` y estableció conexión vía **HTTP**.
* Al aceptar y ejecutar el archivo descargado, los logs registraron una petición DNS repentina hacia un dominio malicioso (**`greatrecipesforme.com`**), redirigiendo el tráfico HTTP hacia este servidor falso.

### 3. Causa Raíz (Root Cause)
El análisis del código fuente reveló que un actor malicioso (exempleado) obtuvo acceso al panel de administración mediante un **ataque de fuerza bruta (*Brute Force Attack*)**, aprovechando que la cuenta mantenía una **contraseña predeterminada** sin modificar. Una vez dentro, inyectó una función JavaScript maliciosa en el sitio y cambió la clave administrativa para bloquear al propietario.

---

## Section 3: Recommend remediations for brute force attacks

Para mitigar esta vulnerabilidad y endurecer la seguridad del sistema (*OS & Account Hardening*), se recomiendan las siguientes medidas:

1. **Implementar Autenticación de Dos Factores (2FA):** Exigir un código de un solo uso (*OTP*) enviado al teléfono o correo además de la contraseña, impidiendo el acceso incluso si las credenciales son comprometidas.
2. **Prohibir contraseñas predeterminadas y reutilizadas:** Configurar políticas de contraseñas que obliguen a cambiar las claves de fábrica inmediatamente y bloqueen el historial de contraseñas anteriores.
3. **Rotación periódica de credenciales:** Establecer actualizaciones obligatorias de contraseñas con mayor frecuencia para reducir la ventana de exposición ante posibles filtraciones.
4. **Limitación de intentos de inicio de sesión (*Account Lockout / Rate Limiting*):** Bloquear temporalmente la cuenta o la IP de origen tras múltiples intentos fallidos consecutivos.

---
[← Volver al Portafolio](./README.md)
