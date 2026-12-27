 # Lista de verificación de controles y cumplimiento

Type an X in the “yes” or “no” column to answer the question: Does Botium Toys currently have this control in place?

## Controls assessment checklist

| Yes | No     | Control           | Explanation |
| :---: | :---: | :--- | :--- |
|     | X | Least Privilege | Actualmente, en la organización todos los empleados sin discriminación o clasificación tienen acceso a la data de los clientes; se necesita limitar el acceso de esta información para reducir riesgos. |
|     | X | Disaster recovery plans | No poseen un plan de recuperación, por lo tanto, se necesita implementar uno para garantizar el funcionamiento de la organización ante un ciberincidente. |
|     | X | Password policies | Los requerimientos para las contraseñas de los usuarios son deficientes, se necesita implementar políticas de seguridad en torno a las contraseñas. |
|     | X | Separation of duties | Necesitan implementar separación de roles acorde a sus funciones y en base al rol y características asignar los privilegios. |
| X |     | Firewall | Cuenta con firewall y reglas de seguridad definidas adecuadamente para el tráfico. |
|     | X | Intrusion detection system (IDS) | El departamento de TI necesita implementar un sistema de detección de intrusiones (IDS) para ayudar a identificar posibles intrusiones por parte de actores de amenazas. |
|     | X | Backups | El departamento de TI necesita contar con copias de seguridad de los datos críticos, en caso de una brecha de seguridad, para garantizar la continuidad del negocio. |
| X |     | Antivirus software | El software antivirus está instalado y es monitoreado regularmente por el departamento de TI. |
|     | X | Manual monitoring, maintenance, and intervention for legacy systems | La lista de activos señala el uso de sistemas heredados (legacy). La evaluación de riesgos indica que estos sistemas se monitorean y mantienen, pero no existe un cronograma regular para esta tarea y los procedimientos o políticas relacionados con su intervención no son claros, lo que podría poner a estos sistemas en riesgo de sufrir una brecha de seguridad. |
|     | X | Encryption | Actualmente no se utiliza el cifrado; implementarlo proporcionaría mayor confidencialidad a la información confidencial. |
|     | X | Password management system | Actualmente no existe un sistema de gestión de contraseñas; implementar este control mejoraría la productividad del departamento de TI y de otros empleados en caso de problemas con las contraseñas. |
| X | | Locks (offices, storefront, warehouse) | La ubicación física de la tienda, que incluye las oficinas principales de la empresa, el local comercial y el almacén de productos, cuenta con cerraduras suficientes. |
| X | | Closed-circuit television (CCTV) surveillance | El circuito cerrado de televisión (CCTV) está instalado y funcionando en la ubicación física de la tienda. |
| X | | Fire detection/prevention (fire alarm, sprinkler system, etc.) | La ubicación física de Botium Toys cuenta con un sistema funcional de detección y prevención de incendios. |

---

## Compliance checklist

Type an X in the “yes” or “no” column to answer the question: Does Botium Toys currently adhere to this compliance best practice?

### Payment Card Industry Data Security Standard (PCI DSS)

| Yes | No | Best practice | Explanation |
| :---: | :---: | :--- | :--- |
|     | X | Only authorized users have access to customers’ credit card information. | Actualmente, todos los empleados tienen acceso a los datos internos de la empresa. |
|     | X | Credit card information is accepted, processed, transmitted, and stored internally, in a secure environment. | La información de las tarjetas de crédito no está cifrada y todos los empleados tienen actualmente acceso a los datos internos, incluida la información de las tarjetas de crédito de los clientes. |
|     | X | Implement data encryption procedures to better secure credit card transaction touchpoints and data. | La empresa no utiliza actualmente el cifrado para garantizar mejor la confidencialidad de la información financiera de los clientes. |
|     | X | Adopt secure password management policies. | Las políticas de contraseñas son mínimas (nominales) y actualmente no existe un sistema de gestión de contraseñas. |

### General Data Protection Regulation (GDPR)

| Yes | No | Best practice | Explanation |
| :---: | :---: | :--- | :--- |
|     | X | E.U. customers’ data is kept private/secured. | La empresa no utiliza actualmente el cifrado para garantizar mejor la confidencialidad de la información financiera de los clientes. |
| X |     | There is a plan in place to notify E.U. customers within 72 hours if their data is compromised/there is a breach. | Existe un plan para notificar a los clientes de la Unión Europea dentro de las 72 horas posteriores a una brecha de seguridad de datos. |
|     | X | Ensure data is properly classified and inventoried. | Los activos actuales han sido inventariados y listados, pero no clasificados. |
| X |     | Enforce privacy policies, procedures, and processes to properly document and maintain data. | Se han desarrollado y aplicado políticas, procedimientos y procesos de privacidad entre los miembros del equipo de TI y otros empleados, según sea necesario. |

### System and Organizations Controls (SOC type 1, SOC type 2)

| Yes | No | Best practice | Explanation |
| :---: | :---: | :--- | :--- |
|     | X | User access policies are established. | Los controles de principio de mínimo privilegio y segregación de funciones no están implementados actualmente; todos los empleados tienen acceso a los datos almacenados internamente. |
|     | X | Sensitive data (PII/SPII) is confidential/private. | Actualmente no se utiliza el cifrado para garantizar mejor la confidencialidad de la información de identificación personal (PII/SPII). |
| X | | Data integrity ensures the data is consistent, complete, accurate, and has been validated. | La integridad de los datos está implementada. |
|     | X | Data is available to individuals authorized to access it. | Si bien los datos están disponibles para todos los empleados, la autorización debe limitarse únicamente a las personas que necesitan acceder a ellos para realizar su trabajo. |

---

### Recommendations|Recomendaciones 

> *In this section, provide recommendations, related to controls and/or compliance needs, that your IT manager could communicate to stakeholders to reduce risks to assets and improve Botium Toys’ security posture.*

Se deben implementar múltiples controles para mejorar la postura de seguridad de Botium Toys y garantizar mejor la confidencialidad de la información confidencial, entre ellos: el principio de mínimo privilegio (*Least Privilege*), planes de recuperación ante desastres, políticas de contraseñas, segregación de funciones, un sistema de detección de intrusiones (IDS), gestión continua de sistemas heredados (*legacy*), cifrado y un sistema de gestión de contraseñas.

Para abordar las brechas en el cumplimiento normativo, Botium Toys necesita implementar controles como el principio de mínimo privilegio, la segregación de funciones y el cifrado. La empresa también necesita clasificar adecuadamente sus activos para identificar controles adicionales que deban implementarse con el fin de mejorar su postura de seguridad y proteger mejor la información confidencial.

---
[← Volver al Portafolio](./README.md)
