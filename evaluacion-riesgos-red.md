# Informe de Evaluación de Riesgos de Seguridad: Endurecimiento de Red

**Rol:** Analista de Seguridad  
**Contexto:** Respuesta post-incidente en organización de medios sociales tras una violación de datos que expuso información de identificación personal (PII) de los clientes.  
**Objetivo:** Mitigar cuatro vulnerabilidades críticas mediante controles de endurecimiento de red (*network hardening*) para prevenir futuras intrusiones y exfiltración de datos.

---

## 1. Hallazgos y Vulnerabilidades Identificadas

Tras realizar una auditoría técnica de la infraestructura de red, se detectaron las siguientes debilidades críticas:

* **Uso compartido de credenciales:** Los empleados utilizan las mismas contraseñas entre sí, eliminando la trazabilidad individual.
* **Credenciales predeterminadas:** La cuenta de administrador de la base de datos mantiene la contraseña de fábrica del proveedor.
* **Ausencia de filtrado de tráfico:** Los firewalls perimetrales carecen de reglas definidas para restringir el tráfico entrante y saliente.
* **Falta de Autenticación Multifactor (MFA):** El acceso a los sistemas depende únicamente de un factor de autenticación (contraseña).

---

## 2. Medidas de Endurecimiento Propuestas

Para remediar los hallazgos y fortalecer la postura de seguridad de la organización, se recomienda implementar los siguientes tres pilares de control:

### A. Configuración de Reglas de Firewall
Establecer políticas estrictas de filtrado de paquetes y control de acceso en los firewalls de la red para gestionar explícitamente el tráfico entrante (*inbound*) y saliente (*outbound*), aplicando el principio de denegación por defecto (*deny-all*).

### B. Política Integral de Contraseñas y Gestión de Identidades
* Prohibir estrictamente el intercambio de credenciales entre colaboradores.
* Exigir contraseñas robustas y únicas (mínimo 12 a 16 caracteres combinando mayúsculas, minúsculas, números y símbolos, alineado con las directrices del NIST).
* Cambiar de inmediato las credenciales predeterminadas del administrador de la base de datos.
* Implementar programas continuos de concientización sobre higiene de credenciales.

### C. Implementación de Autenticación Multifactor (MFA)
Habilitar MFA obligatorio en todos los puntos de acceso crítico, servidores, aplicaciones internas y bases de datos, añadiendo una capa de verificación adicional más allá de la contraseña.

---

## 3. Justificación Técnica y Mitigación de Riesgos

| Medida Recomendada | Vulnerabilidad Mitigada | Impacto en la Seguridad |
| :--- | :--- | :--- |
| **Reglas de Firewall** | Tráfico de red sin filtrar | Bloquea intentos de conexión no autorizados desde el exterior y previene la exfiltración silenciosa de bases de datos hacia servidores externos maliciosos. |
| **Gestión de Contraseñas** | Contraseñas compartidas y credenciales de fábrica | Las credenciales por defecto son públicas y el primer vector de ataque automatizado. Cambiarlas y exigir cuentas individuales cierra el acceso directo a la base de datos y permite auditar quién realiza cada acción. |
| **Autenticación Multifactor (MFA)** | Dependencia de un solo factor | Reduce drásticamente el riesgo de compromiso de cuentas. Incluso si un actor malicioso interno o externo obtiene una contraseña mediante *phishing* o fuerza bruta, no podrá acceder a los datos de los usuarios sin el segundo factor. |

---

## 4. Conclusión

La implementación conjunta de estas tres medidas transforma una arquitectura de red reactiva y expuesta en un entorno con **defensa en profundidad**. Al asegurar el perímetro (firewall), reforzar el control de acceso (MFA) y eliminar fallos humanos y de configuración básica (gestión de credenciales), la organización reduce significativamente su superficie de ataque y protege la integridad de los datos de sus usuarios.

---
[← Volver al Portafolio](./README.md)
