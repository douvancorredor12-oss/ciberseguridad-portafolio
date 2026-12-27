# Reporte de Incidente de Seguridad: Ataque DoS (Inundación ICMP) bajo el Marco NIST CSF

**Rol:** Analista de Ciberseguridad  
**Organización:** Empresa de Diseño Multimedia y Marketing Digital  
**Marco de Referencia:** NIST Cybersecurity Framework (CSF)  

---

## Resumen Ejecutivo
Una empresa de diseño multimedia sufrió un ataque de Denegación de Servicio (DoS) mediante una avalancha de paquetes ICMP (*ping flood*). El incidente interrumpió todos los servicios de red interna durante **dos horas** debido a un cortafuegos (*firewall*) sin configurar que permitió saturar el tráfico.

---

## Análisis del Incidente (NIST CSF)

| Función NIST | Acción y Hallazgos |
| :--- | :--- |
| **Identify (Identificar)** | Se identificó que la vulnerabilidad principal fue la falta de configuración en el cortafuegos perimetral para filtrar el tráfico entrante. Esta brecha permitió que un actor malicioso explotara el protocolo ICMP para saturar los recursos de la organización. Se recomienda realizar auditorías periódicas en la red y dispositivos para detectar fallas de configuración. |
| **Protect (Proteger)** | Para prevenir futuros incidentes y asegurar los activos, se implementaron controles preventivos: creación de una regla en el cortafuegos para limitar la tasa de paquetes ICMP entrantes, verificación de direcciones IP de origen para descartar IP falsificadas (*spoofing*), y configuración de un sistema IPS para filtrar y bloquear tráfico sospechoso. |
| **Detect (Detectar)** | Para mejorar la visibilidad y reducir el tiempo de respuesta ante amenazas, se desplegó un software de supervisión de red encargado de identificar patrones de tráfico anómalos, junto con un sistema IDS para monitorear la red y generar alertas tempranas. |
| **Respond (Responder)** | Durante el ataque, el equipo de gestión de incidentes contuvo la amenaza bloqueando los paquetes ICMP entrantes y desconectando los servicios de red no críticos. Posteriormente, se realizó el análisis forense para determinar la causa raíz y se aplicaron las mejoras en el firewall e IDS/IPS para erradicar la vulnerabilidad. |
| **Recover (Recuperar)** | Una vez contenido el tráfico malicioso y asegurada la red, el equipo restableció de forma segura los servicios de red críticos y luego los no críticos, devolviendo la operatividad normal a la empresa tras dos horas de interrupción. |

---

## Reflexiones y Recomendaciones
Este incidente demuestra cómo una configuración deficiente en el perímetro amplía la superficie de ataque de una organización, permitiendo que protocolos básicos como ICMP detengan la operación del negocio. 

Más allá de las herramientas técnicas implementadas (*firewall*, IDS/IPS y monitoreo), es fundamental:
* Establecer políticas formales de **gestión de cambios y configuración**.
* Realizar **auditorías de seguridad interna periódicas** para garantizar que los controles estén alineados con los riesgos actuales.

---
[← Volver al Portafolio](./README.md)
