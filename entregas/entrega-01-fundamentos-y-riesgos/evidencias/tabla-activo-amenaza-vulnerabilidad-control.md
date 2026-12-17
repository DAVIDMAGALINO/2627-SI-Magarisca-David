# Tabla de referencia anterior — usar la matriz vigente

Este archivo es una referencia de una versión previa. Para datos vigentes, usa [la matriz de riesgos y controles](04_tablas_controles_y_matriz_riesgos.md).

# Tabla activo–amenaza–vulnerabilidad–impacto–control

| Activo | Amenaza | Vulnerabilidad | Impacto | Control recomendado |
|---|---|---|---|---|
| Historia clínica | Acceso no autorizado | Permisos excesivos o cuentas compartidas | Divulgación de datos sensibles y pérdida de confianza | Mínimo privilegio, autenticación individual y registro de accesos |
| Resultados de laboratorio | Modificación o borrado | Falta de controles de integridad y respaldo insuficiente | Diagnóstico incorrecto o atención tardía | Controles de integridad, respaldo y trazabilidad |
| Aplicación web | Robo de credenciales | Contraseña débil o ausencia de autenticación reforzada | Acceso a citas, datos personales o funciones administrativas | Contraseñas robustas, bloqueo y autenticación reforzada |
| Aplicación web | Ataque de formularios o API | Validación insuficiente de entradas | Compromiso de datos o indisponibilidad | Validación centralizada, consultas preparadas y revisión segura |
| Base de datos central | Acceso excesivo de cuentas | Privilegios innecesarios | Modificación masiva o divulgación | Cuentas separadas por función, mínimo privilegio y auditoría |
| Base de datos central | Pérdida de información | Respaldo inexistente o no probado | Interrupción y reconstrucción costosa | Copias periódicas, prueba de restauración y almacenamiento protegido |
| Red LAN | Propagación de malware | Segmentación insuficiente | Interrupción de varios servicios | VLAN, filtrado, protección de endpoints y monitoreo |
| Red Wi-Fi | Acceso no autorizado | Contraseñas compartidas o cifrado débil | Intercepción o uso indebido | WPA2 o WPA3, claves administrativas segregadas y red de invitados |
| Firewall o router | Configuración insegura | Servicios innecesarios o reglas permisivas | Exposición de servicios internos | Revisión de reglas, cierre de puertos y administración restringida |
| Equipos de cómputo | Malware o phishing | Usuarios sin capacitación o sistemas sin actualizar | Robo de credenciales y propagación | Capacitación, parches, protección de endpoints y filtrado |
| Copias de seguridad | Borrado o ransomware | Copias conectadas a la red sin protección | Imposibilidad de recuperación | Separación lógica, cifrado, control de acceso y restauraciones periódicas |
