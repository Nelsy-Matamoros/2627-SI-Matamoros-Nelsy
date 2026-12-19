# Sección 3. Matriz de riesgos y priorización
## Entrega 01 — Repuestos del Pacífico

> **Advertencia académica:** Repuestos del Pacífico es una organización ficticia. Los escenarios de amenaza y vulnerabilidad son hipótesis razonables para fines académicos; no describen incidentes reales ni resultados de pruebas sobre sistemas reales. Las valoraciones de probabilidad e impacto son juicio del analista (⚪).

## 1. Criterios de evaluación

Se utiliza una escala de 1 a 5 para probabilidad e impacto. El nivel de riesgo se obtiene multiplicando ambos valores:

\[
NR = P \times I
\]

| Valor | Probabilidad | Criterio orientativo |
|---:|---|---|
| 1 | Muy baja | El escenario es poco probable y requeriría condiciones excepcionales. |
| 2 | Baja | Puede ocurrir, pero no se espera habitualmente. |
| 3 | Media | Es plausible y existen condiciones que podrían facilitarlo. |
| 4 | Alta | Es probable por la exposición o debilidad identificada. |
| 5 | Muy alta | Es muy probable o podría repetirse con frecuencia si no se trata. |

| Valor | Impacto | Criterio orientativo |
|---:|---|---|
| 1 | Insignificante | Afectación mínima, sin interrupción relevante. |
| 2 | Menor | Demoras o retrabajo limitado en un área. |
| 3 | Moderado | Interrupción parcial, pérdida limitada o afectación a varios usuarios. |
| 4 | Mayor | Interrupción importante, pérdida económica o exposición significativa de información. |
| 5 | Severo | Paralización de procesos esenciales, pérdida extensa de información o consecuencias legales y reputacionales graves. |

| Resultado P×I | Clasificación |
|---:|---|
| 16–25 | Crítico |
| 10–15 | Alto |
| 5–9 | Moderado |
| 1–4 | Bajo |

Los valores no son estadísticas observadas. Se asignan considerando la criticidad CID del activo, su exposición, la vulnerabilidad hipotética y la importancia de los procesos que soporta. Deben revisarse cuando se disponga de información adicional.

## 2. Amenazas y perfiles de atacantes

### 2.1 Amenazas consideradas

- Malware y ransomware que cifren o inutilicen equipos, servidores o bases de datos.
- Phishing e ingeniería social para obtener credenciales.
- Acceso no autorizado por cuentas compartidas, contraseñas débiles o permisos excesivos.
- Errores humanos al registrar, modificar o eliminar datos.
- Pérdida o robo de equipos y documentos.
- Fallas eléctricas, daños físicos o interrupciones de conectividad.
- Explotación de vulnerabilidades o malas configuraciones en el portal y aplicaciones.
- Interceptación o acceso indebido a redes inalámbricas.
- Compromiso de cuentas de correo o almacenamiento en la nube.
- Eliminación, corrupción o indisponibilidad de copias de seguridad.

### 2.2 Perfiles de atacantes

| Perfil | Descripción | Ejemplo de interés o acción |
|---|---|---|
| Interno negligente | Trabajador que comete errores sin intención de causar daño. | Comparte una contraseña o elimina un registro por equivocación. |
| Interno malintencionado | Persona con acceso legítimo que abusa de sus permisos. | Extrae listas de clientes o altera existencias deliberadamente. |
| Atacante externo | Persona ajena que intenta acceder a los servicios expuestos. | Busca cuentas débiles o fallas en el portal web. |
| Ciberdelincuente | Actor que busca beneficio económico. | Envía phishing o intenta desplegar ransomware. |
| Bot automatizado | Programa que explora servicios de forma automática. | Prueba rutas y configuraciones vulnerables del portal. |
| Competidor desleal | Actor que busca obtener información comercial de forma indebida. | Intenta conseguir listas de precios, costos o clientes. |
| Oportunista | Persona que aprovecha una ocasión de acceso físico o digital. | Sustrae una laptop desatendida o usa una sesión abierta. |

## 3. Matriz de riesgos 5×5

| ID | Activo | Amenaza | Vulnerabilidad hipotética | P | I | NR | Clasificación | Tratamiento y medida | Plazo | Origen |
|---|---|---|---|---:|---:|---:|---|---|---|---|
| R-01 | ACT-03 Servidor principal | Ransomware o malware | Actualizaciones incompletas y privilegios administrativos excesivos | 4 | 5 | 20 | Crítico | **Mitigar:** actualizar, limitar privilegios, protección antimalware y respaldos aislados verificados. | 0–30 días | 🟣 / ⚪ |
| R-02 | ACT-04 Base de datos comercial, inventario y facturación | Alteración o eliminación de registros | Permisos amplios y auditoría insuficiente de cambios | 4 | 5 | 20 | Crítico | **Mitigar:** permisos por rol, registro de cambios, respaldo y pruebas de restauración. | 0–30 días | 🟣 / ⚪ |
| R-03 | ACT-07 Sistema interno de gestión | Explotación de vulnerabilidad de aplicación | Software o componentes desactualizados y configuración débil | 3 | 5 | 15 | Alto | **Mitigar:** actualizar componentes, endurecer configuración y revisar accesos. | 1–3 meses | 🟣 / ⚪ |
| R-04 | ACT-08 Autenticación y roles | Robo de credenciales | Contraseñas débiles, reutilizadas o cuentas compartidas | 4 | 5 | 20 | Crítico | **Mitigar:** cuentas individuales, política de credenciales, MFA en cuentas privilegiadas y revisión de permisos. | 0–30 días | 🟣 / ⚪ |
| R-05 | ACT-09 Registros de clientes, proveedores y facturación | Divulgación no autorizada | Acceso a información más allá de las funciones del trabajador | 3 | 5 | 15 | Alto | **Mitigar:** mínimo privilegio, clasificación, cifrado y revisión de accesos. | 1–3 meses | 🟣 / ⚪ |
| R-06 | ACT-06 Portal web de catálogo y pedidos | Ataque automatizado o explotación web | Validación insuficiente de entradas y mantenimiento irregular | 3 | 4 | 12 | Alto | **Mitigar:** actualizaciones, validación de entradas, configuración segura y revisión de registros. | 1–3 meses | 🟣 / ⚪ |
| R-07 | ACT-05 Base de datos de clientes y pedidos | Pérdida o corrupción de datos | Respaldos no probados y permisos de modificación excesivos | 3 | 4 | 12 | Alto | **Mitigar:** respaldos programados, pruebas de restauración y permisos por función. | 0–30 días | 🟣 / ⚪ |
| R-08 | ACT-11 Red LAN y perímetro | Acceso no autorizado o propagación de malware | Ausencia de segmentación interna y reglas de red no revisadas | 3 | 4 | 12 | Alto | **Mitigar:** revisar reglas del firewall, separar invitados y planificar VLAN/ACL. | 1–3 meses | 🟣 / ⚪ |
| R-09 | ACT-14 Servicios en la nube | Compromiso de correo o repositorio de respaldos | MFA no habilitado y permisos de nube excesivos | 3 | 5 | 15 | Alto | **Mitigar:** MFA, revisión de permisos, alertas y protección de copias. | 0–30 días | 🟣 / ⚪ |
| R-10 | ACT-01 Estaciones de trabajo | Phishing o infección por malware | Usuario abre archivos o enlaces maliciosos y el equipo no está actualizado | 4 | 4 | 16 | Crítico | **Mitigar:** capacitación, filtrado, actualizaciones, protección de endpoint y cuentas sin privilegios administrativos. | 0–30 días | 🟣 / ⚪ |
| R-11 | ACT-02 Laptops | Robo o pérdida física | Equipo fuera de instalaciones sin cifrado o bloqueo adecuado | 3 | 3 | 9 | Moderado | **Mitigar:** bloqueo automático, cifrado, inventario y procedimiento de reporte de pérdida. | 1–3 meses | 🟣 / ⚪ |
| R-12 | ACT-12 Wi-Fi corporativa e invitados | Acceso inalámbrico indebido | Clave compartida o separación insuficiente entre invitados y red interna | 3 | 4 | 12 | Alto | **Mitigar:** cambiar credenciales, usar configuración segura y aislar la red de invitados. | 1–3 meses | 🟣 / ⚪ |
| R-13 | ACT-13 Dispositivos móviles | Pérdida o acceso casual a información | Dispositivo sin bloqueo o con datos de trabajo expuestos | 2 | 2 | 4 | Bajo | **Aceptar y reducir:** exigir bloqueo, minimizar datos almacenados y reportar pérdidas. | 3–6 meses | 🟣 / ⚪ |
| R-14 | ACT-10 Costos, márgenes y documentación interna | Divulgación o extracción de información comercial | Archivos compartidos sin permisos diferenciados | 3 | 4 | 12 | Alto | **Mitigar:** restringir carpetas, revisar permisos y registrar accesos. | 1–3 meses | 🟣 / ⚪ |

**Nota sobre el tratamiento:** se utiliza principalmente *Mitigar* porque los riesgos pueden reducirse con controles proporcionales. Para R-13 se acepta el riesgo residual bajo, aplicando medidas sencillas de reducción. No se recomienda transferir o evitar riesgos sin un análisis adicional de viabilidad y consecuencias.

## 4. Mapa de calor 5×5

Los identificadores R-01 a R-14 se ubican según su probabilidad (filas) e impacto (columnas). Las celdas vacías no tienen riesgos asignados en esta evaluación inicial.

| Probabilidad \ Impacto | 1 Insignificante | 2 Menor | 3 Moderado | 4 Mayor | 5 Severo |
|---|---|---|---|---|---|
| **5 Muy alta** | — | — | — | — | — |
| **4 Alta** | — | — | — | R-10 | R-01, R-02, R-04 |
| **3 Media** | — | — | R-11 | R-06, R-07, R-08, R-12, R-14 | R-03, R-05, R-09 |
| **2 Baja** | — | R-13 | — | — | — |
| **1 Muy baja** | — | — | — | — | — |

### Resumen cuantitativo

| Nivel | Cantidad | Riesgos |
|---|---:|---|
| Crítico | 4 | R-01, R-02, R-04, R-10 |
| Alto | 8 | R-03, R-05, R-06, R-07, R-08, R-09, R-12, R-14 |
| Moderado | 1 | R-11 |
| Bajo | 1 | R-13 |
| **Total** | **14** | **R-01 a R-14** |

## 5. Priorización y justificación

La prioridad se establece considerando: (1) el nivel P×I, (2) la criticidad CID del activo, (3) la afectación que tendría sobre ventas, inventario y facturación, y (4) el esfuerzo y costo relativo de aplicar la medida.

- **Prioridad inmediata:** R-01, R-02 y R-04, por su nivel crítico y relación directa con el servidor, la base de datos principal y la autenticación. Las cuentas individuales, el mínimo privilegio, las actualizaciones y los respaldos verificables reducen varias vías de compromiso sin requerir inicialmente una infraestructura compleja.
- **Prioridad alta:** R-10, por la exposición diaria de las estaciones de trabajo; y R-03, R-05, R-06, R-07, R-08, R-09, R-12 y R-14, por su impacto potencial sobre aplicaciones, información, conectividad y servicios en la nube.
- **Prioridad moderada y baja:** R-11 y R-13. Deben tratarse con medidas de protección física y configuración básica, manteniendo su seguimiento.

## 6. Hoja de ruta propuesta

| Horizonte | Acciones principales | Riesgos atendidos | Resultado esperado |
|---|---|---|---|
| **0–30 días** | Crear/revisar cuentas individuales; retirar cuentas innecesarias; limitar privilegios; activar MFA en cuentas administrativas y nube; actualizar servidor y estaciones; establecer respaldos y realizar una prueba de restauración; proteger físicamente el servidor. | R-01, R-02, R-04, R-07, R-09, R-10 | Reducir los riesgos críticos y asegurar una capacidad básica de recuperación. |
| **1–3 meses** | Revisar y endurecer aplicaciones y portal; formalizar permisos de datos y carpetas; revisar reglas de firewall; separar Wi-Fi de invitados; habilitar y revisar registros; cifrar equipos portátiles y datos sensibles cuando sea viable. | R-03, R-05, R-06, R-08, R-11, R-12, R-14 | Mejorar protección de aplicaciones, información y conectividad. |
| **3–6 meses** | Realizar revisión periódica de accesos; repetir pruebas de restauración; capacitar al personal contra phishing; revisar el inventario y el riesgo residual; documentar el procedimiento de incidentes y pérdida de dispositivos. | R-01 a R-14 | Mantener controles, verificar su eficacia y actualizar la evaluación de riesgos. |

## 7. Conclusión

La evaluación inicial identifica riesgos que podrían afectar la confidencialidad, integridad y disponibilidad de los activos de Repuestos del Pacífico. Los riesgos más importantes se relacionan con ransomware en el servidor, alteración de la base de datos principal, robo de credenciales y malware en estaciones de trabajo. Por ello, se recomienda comenzar por la gestión de cuentas y privilegios, las actualizaciones, los respaldos comprobados y la protección de los equipos. La matriz es una estimación académica inicial y debe actualizarse cuando cambien los activos, las amenazas o los controles del escenario.

## Referencias

Center for Internet Security. (2021). *CIS Critical Security Controls Version 8*. https://www.cisecurity.org/controls/v8

International Organization for Standardization. (2022). *ISO/IEC 27002:2022 Information security, cybersecurity and privacy protection — Information security controls*. https://www.iso.org/standard/75652.html

National Institute of Standards and Technology. (2024). *The NIST Cybersecurity Framework (CSF) 2.0* (NIST CSWP 29). https://doi.org/10.6028/NIST.CSWP.29
