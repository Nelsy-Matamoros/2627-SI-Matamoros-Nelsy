# Entrega 04: Seguridad en Redes LAN/Inalámbricas, Monitoreo y Propuesta Final

Carpeta correspondiente a la **Entrega 04** del proyecto de la asignatura **Seguridad Informática (UEA-L-UFPTI-015)**, basada en la [Guía de Prácticas #01](../../guia/Guia_Practicas_01_Seguridad_Informatica.pdf).

> **Estado:** Pendiente de ejecución. Integra las entregas previas y culmina el proyecto para su presentación en la semana 16 en el Aula Virtual (Moodle).

---

## Alcance según las nueve secciones de la guía original

Esta entrega cubre las **Secciones 6, 7, 8 y 9** de la guía:

### Sección 6: Seguridad en redes LAN e inalámbricas
- **6.1.** Diseño o simulación de una red LAN básica relacionada con el escenario organizacional (Cisco Packet Tracer, GNS3, EVE-NG, Draw.io u otra herramienta equivalente).
- **6.2.** Topología que incluya, según el alcance del trabajo: router, switch, equipos finales, servidor, punto de acceso inalámbrico, segmentos de red, VLAN (si aplica), firewall o reglas de filtrado y conexión a internet simulada.
- **6.3.** Identificación de amenazas y problemáticas de seguridad en redes LAN: acceso no autorizado, conexiones no controladas, puertos inseguros, falta de segmentación, tráfico no monitoreado, uso de contraseñas débiles, equipos sin actualización, configuraciones por defecto y riesgos de propagación de malware.
- **6.4.** Propuesta o aplicación de controles de seguridad en la red LAN: segmentación mediante VLAN, listas de control de acceso, contraseñas seguras, desactivación de servicios innecesarios, seguridad de puertos, monitoreo de tráfico, registro de eventos y buenas prácticas de *hardening*.
- **6.5.** Diseño o análisis de una red inalámbrica segura considerando: SSID, autenticación, cifrado WPA2 o WPA3, contraseña robusta, separación de red de invitados, ubicación de puntos de acceso, control de cobertura, actualización de firmware y desactivación de configuraciones inseguras.
- **6.6.** Comparación entre configuraciones inalámbricas inseguras y seguras (redes abiertas, cifrado débil, contraseñas compartidas, WPS habilitado o falta de segmentación).

### Sección 7: Análisis de tráfico, monitoreo y evidencias técnicas
- **7.1.** Uso de Wireshark, herramientas internas del simulador, registros de sistema o herramientas equivalentes para observar tráfico de red en un entorno propio, simulado o autorizado.
- **7.2.** Captura o análisis de tráfico básico: ARP, ICMP, DNS, HTTP, HTTPS/TLS, DHCP, tráfico de autenticación (si aplica) y tráfico generado por pruebas internas del simulador.
- **7.3.** Interpretación básica de los resultados observados: dirección origen, dirección destino, protocolo, tipo de paquete, puerto utilizado, posible riesgo asociado y recomendación de seguridad.
- **7.4.** Complemento del análisis, cuando sea posible, con herramientas de monitoreo o revisión de logs (Wazuh, registros del sistema operativo, eventos del servidor web, logs de base de datos o herramientas equivalentes).
- **7.5.** Presentación de capturas de pantalla claras y explicación técnica de las evidencias obtenidas.

### Sección 8: Propuesta integral de seguridad informática
- **8.1.** Integración de los resultados obtenidos en todas las actividades anteriores para elaborar una propuesta de seguridad informática para la organización seleccionada.
- **8.2.** Inclusión de: descripción del escenario, inventario básico de activos, matriz de riesgos, controles físicos, controles lógicos, controles para aplicación web, controles para base de datos, controles para red LAN, controles para red inalámbrica, políticas básicas de seguridad, recomendaciones de monitoreo, recomendaciones de respaldo y recuperación, y plan básico de respuesta ante incidentes.
- **8.3.** Elaboración de un diagrama final de la solución de seguridad propuesta indicando los principales controles incorporados.
- **8.4.** Justificación de cómo la propuesta contribuye a la confidencialidad, integridad, disponibilidad, trazabilidad y continuidad de los servicios tecnológicos de la organización.

### Sección 9: Presentación final del proyecto
- **9.1.** Redacción del informe final de la práctica en el formato correspondiente de la Universidad Estatal Amazónica (Introducción con citas ≤ 5 años, Desarrollo, Resultados, Conclusiones, Bibliografía con Norma APA 7ma. Edición y Anexos).
- **9.2.** Preparación de un video o exposición virtual de **10 a 15 minutos** que muestre: escenario organizacional seleccionado, activos de información identificados, matriz de riesgos, análisis de seguridad web, análisis de seguridad en base de datos, diseño o simulación de seguridad LAN e inalámbrica, evidencias de herramientas utilizadas, propuesta integral de seguridad y conclusiones generales.
- **9.3.** Inclusión en anexos de: diagramas, capturas de pantalla, matrices de riesgo, tablas de controles, evidencias de simuladores, evidencias de herramientas de análisis y enlace del video con permisos de acceso habilitados.

---

## Organización de carpetas de esta entrega

- [`documento/`](documento/): Diseño de red LAN/WLAN, análisis de tráfico y logs, propuesta integral de seguridad y versión final consolidada del informe en formato UEA.
- [`presentacion/`](presentacion/): Presentación final completa de soporte para la sustentación de 10 a 15 minutos.
- [`guion-video/`](guion-video/): Guion definitivo del video o exposición virtual (10 a 15 minutos) cubriendo los 9 puntos exigidos en la Sección 9.2.
- [`evidencias/`](evidencias/): Archivos de simuladores (Packet Tracer, GNS3, EVE-NG), capturas de Wireshark/logs, diagrama final de la solución y evidencias para los Anexos.
