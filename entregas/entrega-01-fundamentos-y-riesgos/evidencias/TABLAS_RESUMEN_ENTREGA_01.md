# Referencia anterior — usar la matriz e inventario vigentes

Este resumen pertenece a una versión previa y sus códigos y cifras pueden diferir. Para la entrega actual consulta [el inventario CID](02_inventario_y_clasificacion_activos_cid.md) y [las tablas de controles y matriz](04_tablas_controles_y_matriz_riesgos.md).

# Tablas resumidas de la Entrega 01

## Inventario de activos de información

| Código | Activo | Tipo | C | I | D | Propietario | Ubicación |
|---|---|---|---|---|---|---|---|
| A01 | Historia clínica | Información | Alta | Alta | Alta | Dirección médica | Base de datos central |
| A02 | Identificación de pacientes | Información | Alta | Alta | Media | Admisión | Sistema web y base de datos |
| A03 | Citas médicas | Información | Media | Alta | Media | Admisión y especialidades | Sistema web |
| A04 | Resultados de laboratorio | Información | Alta | Alta | Alta | Laboratorio | Sistema clínico |
| A05 | Credenciales de usuarios | Acceso | Alta | Alta | Alta | Soporte TI | Sistemas de autenticación |
| A06 | Aplicación web | Aplicación | Media | Alta | Alta | Dirección tecnológica | Servidor de aplicaciones |
| A07 | Servidor de aplicaciones | Servidor | Media | Alta | Alta | Soporte TI | Centro técnico interno |
| A08 | Base de datos central | Datos | Alta | Alta | Alta | Soporte TI | Centro técnico interno |
| A09 | Equipos de cómputo | Hardware | Media | Alta | Media | Áreas usuarias | Instalaciones internas |
| A10 | Dispositivos móviles | Hardware | Alta | Alta | Media | Usuarios autorizados | Instalaciones o traslado autorizado |
| A11 | Red LAN | Infraestructura | Media | Alta | Alta | Soporte TI | Instalaciones internas |
| A12 | Red Wi-Fi | Infraestructura | Media | Alta | Media | Soporte TI | Instalaciones internas |
| A13 | Punto de acceso | Red | Media | Alta | Media | Soporte TI | Áreas internas |
| A14 | Firewall o router | Seguridad de red | Media | Alta | Alta | Soporte TI | Entrada de red |
| A15 | Copias de seguridad | Respaldo | Alta | Alta | Alta | Soporte TI | Medio protegido |
| A16 | Registro de eventos | Información | Alta | Alta | Media | Administración y TI | Sistema centralizado o local |
| A17 | Credenciales administrativas | Acceso | Alta | Alta | Alta | Dirección y soporte TI | Gestor de accesos |
| A18 | Datos de farmacia | Información | Alta | Alta | Alta | Farmacia | Sistema administrativo |

C = confidencialidad; I = integridad; D = disponibilidad.

## Matriz básica de riesgos

| ID | Activo afectado | Amenaza | Vulnerabilidad | Prob. | Impacto | Nivel | Tratamiento recomendado |
|---|---|---|---|---|---|---|---|
| R01 | Historia clínica | Acceso no autorizado | Permisos excesivos | Media | Alta | Alto | Mínimo privilegio, autenticación reforzada y auditoría |
| R02 | Base de datos central | Pérdida o cifrado por ransomware | Copias insuficientes o no probadas | Media | Alta | Alto | Respaldo protegido, separación lógica y pruebas de restauración |
| R03 | Credenciales administrativas | Phishing | Ausencia de autenticación reforzada | Alta | Alta | Alto | Capacitación, autenticación reforzada y alertas |
| R04 | Red interna | Propagación de malware | Falta de segmentación | Media | Alta | Alto | VLAN, filtrado, protección de endpoints y monitoreo |
| R05 | Aplicación web | Ataque mediante formularios o API | Validación insuficiente | Media | Alta | Alto | Validación de entradas y controles de desarrollo seguro |
| R06 | Resultados de laboratorio | Modificación de registros | Falta de trazabilidad o integridad | Baja | Alta | Medio | Auditoría de cambios y revisión por roles |
| R07 | Red Wi-Fi | Acceso no autorizado | WPA débil o clave compartida | Media | Media | Medio | WPA2 o WPA3, aislamiento de invitados y revisión periódica |
| R08 | Equipos de cómputo | Malware | Sistemas sin actualizar | Alta | Media | Alto | Parches, protección de endpoints y control de aplicaciones |
| R09 | Copias de seguridad | Borrado por usuario o malware | Acceso de cuentas administrativas | Media | Alta | Alto | Acceso restringido, cifrado y separación de respaldos |
| R10 | Servicios críticos | Interrupción de Internet o electricidad | Dependencias no documentadas | Media | Media | Medio | Procedimientos de continuidad y alternativas operativas |
| R11 | Área técnica | Acceso físico no autorizado | Control de ingreso débil | Baja | Alta | Medio | Registro de acceso, llaves controladas y supervisión |
| R12 | Equipos móviles | Robo o pérdida | Falta de bloqueo o cifrado | Baja | Media | Bajo | Bloqueo automático, cifrado y borrado administrativo |

Escala: probabilidad Baja, Media o Alta; impacto Bajo, Medio o Alto. Nivel Alto corresponde a riesgo prioritario.

## Relación activo–amenaza–vulnerabilidad–impacto–control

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

## Archivos asociados

- `inventario-activos.csv`: versión tabular UTF-8 para hojas de cálculo.
- `matriz-riesgos.csv`: versión tabular UTF-8 para hojas de cálculo.
- `tabla-activo-amenaza-vulnerabilidad-control.md`: relación detallada.
- `diagrama-entorno-tecnologico.png`: diagrama general exportable.