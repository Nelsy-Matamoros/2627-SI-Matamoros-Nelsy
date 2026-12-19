# Fundamentos de seguridad, estándares y controles
## Entrega 01 — Repuestos del Pacífico

> **Aviso académico:** Repuestos del Pacífico es una organización ficticia. La infraestructura, los procesos y los controles descritos representan un escenario académico controlado y no una auditoría de una empresa real. Los controles señalados como existentes son supuestos del escenario, no evidencias de implementación real.

## 1. Objetivo

Establecer los fundamentos de seguridad de la información aplicables a Repuestos del Pacífico y relacionarlos con estándares y marcos reconocidos. El análisis toma como referencia los 14 activos identificados en el inventario y prioriza medidas viables para una pequeña empresa.

## 2. Aplicación de ocho conceptos de seguridad

| Concepto | Definición | Aplicación en Repuestos del Pacífico | Ejemplo |
|---|---|---|---|
| Confidencialidad | Garantiza que la información solo sea conocida por personas o sistemas autorizados. | Limitar el acceso a datos de clientes, proveedores, facturación, costos y márgenes. | El personal de ventas consulta los datos necesarios para atender pedidos, pero no accede a los costos internos ni a la información financiera completa. |
| Integridad | Protege la exactitud y completitud de la información frente a cambios no autorizados o errores. | Controlar las modificaciones de inventario, precios, facturas y pedidos. | Una modificación de existencias debe quedar asociada a una cuenta autorizada y conservar un registro de quién la realizó. |
| Disponibilidad | Permite que la información y los servicios estén accesibles cuando la operación los necesita. | Mantener operativos el servidor, el sistema interno, las bases de datos, el portal y los respaldos. | Si el servidor principal falla, se activa un procedimiento de recuperación a partir de una copia de seguridad verificada. |
| Autenticación | Comprueba la identidad de una persona o sistema antes de permitir el acceso. | Utilizar cuentas individuales y credenciales únicas; reforzar las cuentas administrativas con MFA cuando sea posible. | Cada trabajador inicia sesión con su propia cuenta, evitando usuarios compartidos para ventas y bodega. |
| Autorización | Determina qué acciones y recursos puede utilizar una identidad ya autenticada. | Asignar permisos según el puesto y el principio de mínimo privilegio. | El personal de bodega registra movimientos de inventario, mientras que solo el personal autorizado de contabilidad modifica parámetros de facturación. |
| Trazabilidad | Permite reconstruir quién realizó una acción, cuándo y sobre qué recurso. | Registrar accesos, cambios de inventario, anulaciones de facturas y operaciones administrativas. | Ante una diferencia de stock, se revisa el historial para identificar la cuenta, fecha y modificación realizada. |
| No repudio | Aporta evidencias para impedir que una parte niegue posteriormente una acción que realizó, dentro del contexto técnico y legal aplicable. | Conservar registros protegidos, identificadores individuales, marcas de tiempo y comprobantes de transacciones. | Una aprobación de ajuste de inventario queda asociada a la cuenta individual del responsable y a un registro de auditoría. Un registro por sí solo no garantiza no repudio jurídico. |
| Continuidad | Prepara a la organización para mantener o recuperar procesos esenciales ante interrupciones. | Definir respaldos, responsables, procedimientos alternativos y pruebas de restauración. | Si el portal deja de funcionar, se reciben temporalmente los pedidos por un canal alternativo documentado y luego se reconcilian en el sistema. |

## 3. Relación con ISO/IEC 27001:2022

ISO/IEC 27001:2022 establece requisitos para crear, mantener y mejorar un Sistema de Gestión de Seguridad de la Información (SGSI). Para el escenario se consideran pertinentes las cláusulas del 4 al 10:

| Cláusula | Tema | Aplicación propuesta |
|---|---|---|
| 4 | Contexto de la organización | Identificar procesos, partes interesadas, activos y alcance del escenario. |
| 5 | Liderazgo | Asignar responsabilidades de seguridad a Gerencia y al responsable de TI. |
| 6 | Planificación | Evaluar riesgos, establecer objetivos y seleccionar tratamientos y controles. |
| 7 | Apoyo | Asignar recursos, competencias, concienciación y documentación. |
| 8 | Operación | Ejecutar los procesos de evaluación y tratamiento de riesgos. |
| 9 | Evaluación del desempeño | Revisar registros, indicadores, cumplimiento y resultados de controles. |
| 10 | Mejora | Corregir deficiencias y mejorar continuamente las medidas. |

**Nota:** Las cláusulas 4 a 10 son requisitos del sistema de gestión. No significan que la empresa ficticia esté certificada. La selección de controles debe justificarse a partir de los riesgos; el Anexo A es un conjunto de referencia para comprobar que no se omitan controles necesarios.

## 4. Controles de referencia ISO/IEC 27002:2022

Los siguientes controles se proponen como referencias pertinentes. Su selección definitiva deberá justificarse con la evaluación de riesgos y la Declaración de Aplicabilidad, cuando corresponda.

| Identificador | Nombre del control (resumen) | Aplicación en el escenario |
|---|---|---|
| 5.15 | Control de acceso | Definir reglas para acceder a sistemas, información y recursos. |
| 5.16 | Gestión de identidades | Mantener identidades individuales para trabajadores y cuentas de servicio. |
| 5.17 | Información de autenticación | Proteger contraseñas y demás secretos de autenticación. |
| 5.18 | Derechos de acceso | Asignar, revisar y retirar permisos según funciones laborales. |
| 5.24 | Planificación y preparación para la gestión de incidentes | Definir responsables, canales y procedimientos para incidentes. |
| 5.30 | Preparación de las TIC para la continuidad del negocio | Preparar la recuperación de sistemas y servicios tecnológicos. |
| 7.1 | Perímetros de seguridad física | Delimitar y proteger las áreas que contienen equipos e información. |
| 7.2 | Entrada física | Autorizar y registrar el ingreso a áreas restringidas. |
| 7.4 | Monitoreo de seguridad física | Vigilar áreas sensibles de acuerdo con el riesgo y los recursos disponibles. |
| 8.1 | Dispositivos de usuario final | Proteger estaciones de trabajo, laptops y dispositivos móviles. |
| 8.5 | Autenticación segura | Aplicar mecanismos adecuados de autenticación. |
| 8.8 | Gestión de vulnerabilidades técnicas | Identificar, evaluar y corregir vulnerabilidades de sistemas y aplicaciones. |
| 8.13 | Copias de seguridad de la información | Mantener respaldos y comprobar que puedan restaurarse. |
| 8.15 | Registro de eventos | Generar y proteger registros de actividad relevante. |
| 8.16 | Actividades de monitoreo | Revisar eventos para detectar comportamientos anómalos. |
| 8.24 | Uso de criptografía | Proteger información mediante cifrado cuando corresponda. |

## 5. Relación con NIST Cybersecurity Framework 2.0

NIST CSF 2.0 organiza los resultados de ciberseguridad en seis funciones. Se utilizan las categorías y subcategorías pertinentes como orientación para el escenario.

| Función | Categoría / subcategoría | Aplicación en Repuestos del Pacífico |
|---|---|---|
| Govern (GV) | GV.RR — Roles, responsabilidades y autoridades | Definir quién administra cuentas, autoriza cambios y responde ante incidentes. |
| Govern (GV) | GV.PO — Política, procesos y procedimientos | Documentar reglas de acceso, respaldo, uso aceptable y reporte de incidentes. |
| Identify (ID) | ID.AM — Gestión de activos | Mantener actualizado el inventario ACT-01 a ACT-14 y sus responsables. |
| Identify (ID) | ID.RA — Evaluación de riesgos | Analizar amenazas, vulnerabilidades, probabilidad e impacto. |
| Protect (PR) | PR.AA — Gestión de identidades, autenticación y control de acceso | Usar cuentas individuales, permisos por rol y MFA para accesos de mayor riesgo. |
| Protect (PR) | PR.DS — Seguridad de los datos | Clasificar, respaldar y proteger datos de clientes, facturación y costos. |
| Protect (PR) | PR.PS — Seguridad de plataformas | Mantener sistemas actualizados y configuraciones seguras. |
| Protect (PR) | PR.IR — Resiliencia de infraestructura tecnológica | Preparar servicios, redes y respaldos para resistir interrupciones. |
| Detect (DE) | DE.CM — Monitoreo continuo | Revisar registros de acceso, red, servidor y aplicaciones. |
| Respond (RS) | RS.MA — Gestión de incidentes | Activar el procedimiento de atención, asignar responsables y documentar acciones. |
| Recover (RC) | RC.RP — Ejecución del plan de recuperación | Restaurar datos y servicios desde respaldos y verificar su integridad. |

## 6. Relación con CIS Controls v8 — Implementation Group 1 (IG1)

IG1 reúne salvaguardas esenciales de higiene cibernética y constituye un punto de partida adecuado para organizaciones con recursos limitados. Se seleccionan las siguientes referencias de CIS Controls v8; antes de declarar cumplimiento, se debe comprobar el texto exacto en la versión utilizada por la asignatura.

| Control / salvaguarda | Aplicación propuesta |
|---|---|
| Control 1 — Inventario y control de activos empresariales | Mantener inventario de estaciones, laptops, servidor, red y servicios en la nube. |
| Control 2 — Inventario y control de activos de software | Registrar sistemas operativos y aplicaciones autorizadas. |
| Control 3 — Protección de datos | Clasificar datos, definir responsables y restringir su acceso. |
| Control 4 — Configuración segura de activos y software | Aplicar configuraciones seguras y retirar servicios innecesarios. |
| Control 5 — Gestión de cuentas | Mantener inventario de cuentas y deshabilitar las que ya no se necesitan. |
| Control 6 — Gestión del control de acceso | Aprobar y retirar permisos según el puesto; aplicar MFA donde corresponda. |
| Control 8 — Gestión de registros de auditoría | Recopilar registros importantes y revisarlos periódicamente. |
| Control 11 — Recuperación de datos | Realizar copias de seguridad y comprobar periódicamente su restauración. |

## 7. Diez medidas de seguridad física y lógica

Los costos se expresan como niveles relativos de esfuerzo para no atribuir precios comerciales no verificados. Las medidas son propuestas; no se afirma que estén implementadas.

| N.º | Tipo | Medida propuesta | Activos relacionados | Prioridad | Esfuerzo | Justificación |
|---|---|---|---|---|---|---|
| 1 | Física | Mantener el servidor en un espacio cerrado, con acceso limitado al responsable autorizado y registro de visitas. | ACT-03, ACT-11 | Alta | Bajo–medio | Reduce manipulación, robo o desconexión accidental del servidor y equipos de red. |
| 2 | Física | Proteger estaciones y laptops con bloqueo automático de pantalla y resguardo al finalizar la jornada. | ACT-01, ACT-02 | Alta | Bajo | Disminuye el acceso oportunista a sesiones abiertas y la exposición de información. |
| 3 | Física | Establecer normas para visitantes y proveedores: identificación, acompañamiento y prohibición de acceso no autorizado a áreas técnicas. | ACT-03, ACT-11, ACT-04 | Media | Bajo | Evita que terceros accedan sin supervisión a equipos o documentos sensibles. |
| 4 | Física | Proteger equipos críticos frente a cortes eléctricos mediante UPS y apagado controlado, según presupuesto. | ACT-03, ACT-11 | Alta | Medio | Reduce interrupciones y daños por apagados inesperados. |
| 5 | Física/operativa | Definir un procedimiento de respaldo externo y conservar al menos una copia separada de los equipos principales. | ACT-04, ACT-05, ACT-14 | Alta | Medio | Facilita recuperar información ante fallas, errores o ransomware. |
| 6 | Lógica | Crear cuentas individuales, eliminar cuentas compartidas y revisar permisos por área aplicando mínimo privilegio. | ACT-08, ACT-07, ACT-04, ACT-05 | Alta | Bajo | Mejora autenticación, autorización y trazabilidad de las operaciones. |
| 7 | Lógica | Activar MFA en cuentas administrativas, acceso remoto y servicios en la nube cuando el proveedor lo permita. | ACT-08, ACT-14, ACT-03 | Alta | Bajo–medio | Reduce el riesgo de acceso indebido si una contraseña se filtra. |
| 8 | Lógica | Mantener sistemas operativos, aplicaciones y firmware actualizados; retirar software innecesario. | ACT-01, ACT-02, ACT-03, ACT-06, ACT-07, ACT-11 | Alta | Medio | Disminuye la exposición a vulnerabilidades conocidas. |
| 9 | Lógica | Proteger datos sensibles mediante permisos por rol, cifrado en tránsito y cifrado en reposo cuando sea viable. | ACT-04, ACT-05, ACT-09, ACT-10, ACT-14 | Alta | Medio | Reduce divulgación y modificación no autorizada de información comercial y personal. |
| 10 | Lógica | Activar registros de accesos y cambios críticos; revisar alertas y conservar registros protegidos. | ACT-03, ACT-07, ACT-08, ACT-11 | Media–alta | Medio | Permite detectar anomalías e investigar incidentes con evidencia. |

## 8. Controles prioritarios para los activos críticos

El inventario CID identificó como críticos (valor 9) los activos ACT-03 (servidor principal), ACT-04 (base de datos comercial, inventario y facturación), ACT-07 (sistema interno de gestión) y ACT-08 (autenticación y roles). Por ello, se priorizan:

1. **Cuentas individuales, mínimo privilegio y MFA:** protegen el sistema de autenticación y reducen el uso indebido de cuentas con acceso al servidor y las aplicaciones.
2. **Respaldo y prueba de restauración:** protegen la disponibilidad e integridad de las bases de datos y del sistema interno.
3. **Actualizaciones y configuración segura:** disminuyen vulnerabilidades en servidor, aplicaciones y equipos de usuario.
4. **Registro y revisión de eventos:** permiten identificar cambios inusuales en inventario, facturación, permisos y accesos.
5. **Protección física del servidor y de la red:** reduce riesgos de robo, manipulación, daño accidental o interrupción.

La implementación debe ser gradual, comenzando por las medidas de bajo costo y mayor reducción de riesgo. Las medidas se validarán y ajustarán en la matriz de riesgos de la Sección 3.

## 9. Tabla de relación preliminar activo–amenaza–control

Esta tabla es una relación inicial para orientar la evaluación de riesgos posterior. No sustituye la matriz 5×5 de la Sección 3.

| Activo | Amenaza | Vulnerabilidad posible | Impacto | Control relacionado | NIST CSF 2.0 | Origen |
|---|---|---|---|---|---|---|
| ACT-03 | Ransomware o falla del servidor | Actualizaciones insuficientes o respaldos no probados | Interrupción de servicios y pérdida de información | ISO 8.8, 8.13; CIS 4, 11 | PR.PS, PR.IR, RC.RP | 🟣 / ⚪ |
| ACT-04 | Alteración o eliminación de registros | Permisos excesivos o falta de auditoría | Errores de inventario y facturación | ISO 5.15, 5.18, 8.15 | PR.AA, PR.DS, DE.CM | 🟣 / ⚪ |
| ACT-07 | Explotación de vulnerabilidad de aplicación | Software desactualizado o configuración débil | Interrupción de ventas y gestión | ISO 8.8, 8.16 | PR.PS, DE.CM | 🟣 / ⚪ |
| ACT-08 | Robo de credenciales | Contraseñas débiles o cuentas compartidas | Acceso no autorizado a sistemas críticos | ISO 5.16, 5.17, 5.18, 8.5; CIS 5, 6 | PR.AA | 🟣 / ⚪ |
| ACT-09 | Divulgación de datos de clientes | Acceso sin necesidad de conocer o cifrado insuficiente | Afectación de privacidad y confianza | ISO 5.15, 8.24; CIS 3 | PR.AA, PR.DS | 🟣 / ⚪ |
| ACT-11 | Intrusión o indisponibilidad de red | Configuración débil y falta de segmentación | Afectación de servicios internos y portal | ISO 8.8, 8.16 | PR.PS, DE.CM | 🟣 / ⚪ |
| ACT-14 | Compromiso de cuenta de nube o pérdida de respaldos | MFA no habilitado o copias no verificadas | Exposición de correo o imposibilidad de recuperar datos | ISO 5.17, 5.23, 8.13, 8.24; CIS 6, 11 | PR.AA, PR.DS, RC.RP | 🟣 / ⚪ |

## 10. Conclusión

La seguridad de Repuestos del Pacífico requiere combinar controles organizativos, físicos y lógicos. La aplicación de confidencialidad, integridad, disponibilidad, autenticación, autorización, trazabilidad, no repudio y continuidad permite proteger los procesos de ventas, inventario, compras y facturación. La relación con ISO/IEC 27001:2022, ISO/IEC 27002:2022, NIST CSF 2.0 y CIS Controls v8 proporciona una guía para seleccionar medidas proporcionales al tamaño y los recursos de la organización. La prioridad inicial debe centrarse en los activos críticos, la gestión de accesos, los respaldos, las actualizaciones y el registro de eventos.

## Referencias

Center for Internet Security. (2021). *CIS Critical Security Controls Version 8*. https://www.cisecurity.org/controls/v8

International Organization for Standardization. (2022a). *ISO/IEC 27001:2022 Information security, cybersecurity and privacy protection — Information security management systems — Requirements*. https://www.iso.org/standard/27001

International Organization for Standardization. (2022b). *ISO/IEC 27002:2022 Information security, cybersecurity and privacy protection — Information security controls*. https://www.iso.org/standard/75652.html

National Institute of Standards and Technology. (2024). *The NIST Cybersecurity Framework (CSF) 2.0* (NIST CSWP 29). https://doi.org/10.6028/NIST.CSWP.29
