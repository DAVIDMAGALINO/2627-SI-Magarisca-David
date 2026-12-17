# Borrador anterior — no usar para la entrega

Este archivo corresponde a una versión previa. La versión vigente, alineada con la guía y con las evidencias actuales, es [INFORME_AVANCE_01.md](INFORME_AVANCE_01.md); consulta también su PDF. No cites cifras ni controles de este borrador.

# Entrega 01: Fundamentos y riesgos

## Asignatura

Seguridad Informática (`UEA-L-UFPTI-015`), Universidad Estatal Amazónica.

## Entidad del caso de estudio

**Clínica Integral Amazónica del Sur**

Organización ficticia dedicada a la atención ambulatoria y a servicios complementarios de diagnóstico. El escenario considera aproximadamente 40 usuarios internos distribuidos en admisión y recepción, medicina general y especialidades, enfermería, laboratorio clínico, farmacia, administración y soporte de tecnologías de la información. Los pacientes pueden consultar información y solicitar citas mediante un sistema web.

La organización utiliza un sistema web de citas y gestión clínica, una base de datos central, una red local, una red inalámbrica segmentada y un enlace a Internet. Los activos descritos son representativos de un entorno académico y no corresponden a una institución real.

# 1. Caracterización del entorno organizacional y activos de información

## 1.1. Selección del entorno organizacional

Se seleccionó una clínica ambulatoria ficticia como entorno organizacional. La atención médica requiere disponibilidad continua de la historia clínica, los resultados de laboratorio y el registro de citas. Asimismo, la organización maneja datos personales y datos sensibles que deben tratarse bajo confidencialidad, integridad y trazabilidad.

El escenario se presenta como una organización pequeña y mediana. Su superficie tecnológica se concentra en una oficina principal, una sala de servidores o un área técnica controlada, estaciones de trabajo, dispositivos móviles autorizados, una red LAN, una red Wi-Fi segmentada y servicios web locales o alojados.

## 1.2. Contexto general de la organización

| Elemento | Descripción |
|---|---|
| Nombre | Clínica Integral Amazónica del Sur |
| Actividad principal | Atención ambulatoria, especialidades, enfermería, laboratorio clínico y farmacia |
| Usuarios internos aproximados | 40 usuarios |
| Áreas | Admisión y recepción, medicina general y especialidades, enfermería, laboratorio clínico, farmacia, administración y soporte TI |
| Usuarios externos | Pacientes que consultan en línea y solicitan citas |
| Sistemas principales | Sistema web de citas, gestión clínica, laboratorio, farmacia, correo y administración |
| Base de datos | Base central de usuarios, citas, información clínica y registros administrativos |
| Conectividad | Red LAN interna, red Wi-Fi segmentada, red de invitados y acceso a Internet |
| Necesidades de protección | Confidencialidad de datos personales y clínicos, integridad de historias y resultados, disponibilidad del servicio y continuidad operativa |

Los procesos críticos son la atención clínica, el registro de pacientes, la emisión de citas, la entrega de resultados, la facturación administrativa y la consulta de información por el personal autorizado.

## 1.3. Inventario de activos de información

| Código | Activo | Descripción | Propietario funcional | Ubicación o entorno |
|---|---|---|---|---|
| A01 | Historia clínica | Información personal y clínica de pacientes | Dirección médica | Base de datos central |
| A02 | Identificación de pacientes | Datos de contacto y documentos de registro | Admisión | Sistema web y base de datos |
| A03 | Citas médicas | Agenda, disponibilidad y confirmaciones | Admisión y especialidades | Sistema web de citas |
| A04 | Resultados de laboratorio | Resultados asociados a pruebas clínicas | Laboratorio | Sistema clínico y almacenamiento |
| A05 | Credenciales de usuarios | Contraseñas, cuentas y tokens de acceso | Soporte TI | Sistemas de autenticación |
| A06 | Aplicación web | Sistema de citas y gestión clínica | Dirección tecnológica | Servidor de aplicaciones |
| A07 | Servidor de aplicaciones | Procesa funciones clínicas y administrativas | Soporte TI | Centro técnico interno |
| A08 | Servidor o motor de base de datos | Almacena la información central | Soporte TI | Centro técnico interno |
| A09 | Equipos de cómputo | PCs de recepción, consultas y administración | Áreas usuarias | Instalaciones internas |
| A10 | Dispositivos móviles | Equipos autorizados para funciones administrativas o clínicas | Usuarios autorizados | Instalaciones o traslado autorizado |
| A11 | Red LAN | Interconecta los equipos internos y los servicios centrales | Soporte TI | Instalaciones internas |
| A12 | Red Wi-Fi | Conecta usuarios internos y dispositivos autorizados | Soporte TI | Instalaciones internas |
| A13 | Punto de acceso | Brinda conectividad inalámbrica y aplica políticas | Soporte TI | Áreas clínicas y administrativas |
| A14 | Firewall o router | Controla el acceso a Internet y las redes internas | Soporte TI | Entrada de red |
| A15 | Copias de seguridad | Respaldo de bases de datos y configuraciones | Soporte TI | Medio local y externo controlado |
| A16 | Registro de eventos | Logs de autenticación, aplicación, base de datos y red | Administración y TI | Sistemas centralizados o locales |
| A17 | Credenciales administrativas | Cuentas con permisos elevados | Dirección y soporte TI | Gestor de accesos y sistemas |
| A18 | Aplicaciones y datos de farmacia | Inventario, dispensación y movimientos | Farmacia | Sistema administrativo |

## 1.4. Clasificación por confidencialidad, integridad y disponibilidad

La escala usada es Alta, Media y Baja. Alta significa que la pérdida o alteración produce consecuencias graves para la atención, la privacidad o la continuidad.

| Activo | Confidencialidad | Integridad | Disponibilidad | Justificación resumida |
|---|---|---|---|---|
| Historia clínica | Alta | Alta | Alta | Contiene datos sensibles y su alteración o ausencia afecta diagnósticos y atención |
| Identificación de pacientes | Alta | Alta | Media | Permite asociar datos con la persona y evitar registros incorrectos |
| Citas médicas | Media | Alta | Media | Una modificación incorrecta puede afectar la atención y la programación |
| Resultados de laboratorio | Alta | Alta | Alta | Deben mantenerse privados, exactos y disponibles para el personal autorizado |
| Credenciales de usuarios | Alta | Alta | Alta | Su compromiso permite accesos no autorizados y altera la trazabilidad |
| Aplicación web | Media | Alta | Alta | Sus fallos afectan citas, consultas y gestión clínica |
| Servidor de aplicaciones | Media | Alta | Alta | Un fallo puede detener los servicios principales |
| Base de datos central | Alta | Alta | Alta | Es el repositorio central de información clínica y administrativa |
| Equipos de cómputo | Media | Alta | Media | Los datos locales y el acceso a sistemas dependen de ellos |
| Dispositivos móviles | Alta | Alta | Media | Pueden contener sesiones activas o datos temporales |
| Red LAN | Media | Alta | Alta | Una interrupción puede aislar áreas completas |
| Red Wi-Fi | Media | Alta | Media | Debe evitar accesos no autorizados y mantener disponibilidad adecuada |
| Firewall o router | Media | Alta | Alta | Su configuración determina el acceso externo y la continuidad |
| Copias de seguridad | Alta | Alta | Alta | Permiten recuperar información ante pérdida o corrupción |
| Registro de eventos | Alta | Alta | Media | Son esenciales para investigar incidentes y mantener trazabilidad |

## 1.5. Diagrama general del entorno tecnológico

El diagrama general debe representar usuarios internos, pacientes externos, áreas principales, red LAN, red Wi-Fi, punto de acceso, firewall, router o enlace de Internet, servidor de aplicaciones, base de datos central, sistema de autenticación, servicios web y copias de seguridad. También deben señalarse las zonas o segmentos propuestos y los controles básicos que protegen el acceso.

El diagrama fuente editable se incluye en `evidencias/diagrama-entorno-tecnologico.md`. También se ofrecen exportaciones PNG y SVG listas para insertar en el informe y la presentación.

El diagrama debe cumplir las siguientes especificaciones:

- Diferenciar claramente usuarios internos y pacientes externos.
- Separar la red LAN corporativa, la red Wi-Fi institucional y una red de invitados.
- Ubicar el firewall y el router antes del acceso a Internet.
- Representar el servidor de aplicaciones y la base de datos central como activos críticos.
- Mostrar el flujo lógico hacia el sistema web de citas y gestión clínica.
- Incluir autenticación centralizada o equivalente y registro de eventos.
- Representar copias de seguridad y su desconexión o separación lógica adecuada.
- Utilizar bordes o leyendas para identificar controles físicos y lógicos.

No se presenta una topología técnica como evidencia ejecutada, puesto que esta entrega no incluye simulaciones ni pruebas.

# 2. Fundamentos, modelos y estándares de seguridad informática

## 2.1. Conceptos básicos aplicados al caso

| Concepto | Aplicación en la clínica |
|---|---|
| Confidencialidad | Limitar el acceso a historias clínicas, resultados y datos personales a usuarios autorizados |
| Integridad | Evitar modificaciones no autorizadas en citas, registros médicos y resultados |
| Disponibilidad | Mantener accesibles los servicios críticos durante el horario operativo y ante fallos controlados |
| Autenticación | Verificar la identidad del personal y de los usuarios que acceden al sistema |
| Autorización | Otorgar permisos según funciones, como médico, enfermería, laboratorio o administración |
| Trazabilidad | Registrar acciones relevantes con usuario, fecha, hora y recurso afectado |
| No repudio | Conservar registros confiables de acciones críticas y evitar que un usuario niegue una operación registrada |
| Continuidad de servicios | Mantener respaldos, recuperación y procedimientos temporales ante interrupciones |

## 2.2. Modelos y estándares de seguridad

### ISO/IEC 27001

La clínica puede adoptar un Sistema de Gestión de Seguridad de la Información con evaluación del contexto, identificación de interesados, evaluación de riesgos, objetivos, responsables y mejora continua. Los controles se ajustan al alcance seleccionado y a la criticidad de la información clínica.

### ISO/IEC 27002

Puede utilizarse como referencia para definir controles de autenticación, control de acceso, gestión de activos, respaldo, continuidad, registro de eventos, seguridad física y criptografía. Los controles deben justificarse según el riesgo y no aplicarse de manera automática sin análisis.

### Marco de Ciberseguridad del NIST

La gestión puede organizarse en funciones de Identificar, Proteger, Detectar, Responder y Recuperarse:

- Identificar activos, procesos críticos y riesgos.
- Proteger con control de acceso, actualización y respaldo.
- Detectar mediante monitoreo y revisión de registros.
- Responder mediante procedimientos y responsables definidos.
- Recuperarse mediante restauración probada y continuidad operativa.

### Gestión de riesgos

La clínica debe documentar activos, amenazas, vulnerabilidades, probabilidad, impacto, nivel de riesgo y tratamiento. La valoración debe revisarse cuando cambien servicios, usuarios, permisos o amenazas relevantes.

### Políticas internas propuestas

- Política de uso aceptable de equipos y sistemas.
- Política de cuentas, contraseñas y autenticación reforzada.
- Política de mínimo privilegio y revisión periódica de roles.
- Política de respaldo, conservación y restauración.
- Política de uso de dispositivos móviles.
- Política de acceso físico a áreas técnicas y equipos.
- Política de reporte y atención de incidentes.
- Política de acceso remoto y uso de redes.

Las políticas deben incluir responsables, alcance, sanciones proporcionales, revisión periódica y mecanismos de capacitación.

## 2.3. Medidas de seguridad física y lógica aplicables

| Tipo | Medida | Aplicación |
|---|---|---|
| Física | Control de acceso al área técnica | Llaves, tarjetas o registro de ingreso a servidores y equipos críticos |
| Física | Protección contra polvo, calor y humedad | Ubicar infraestructura en un área ventilada y protegida |
| Física | Bloqueo de equipos | Cierres físicos o controles de cable para estaciones críticas |
| Física | Pantallas con protección visual | Evitar exposición involuntaria de historias clínicas en áreas públicas |
| Física | Apagado y custodia de dispositivos móviles | Políticas de uso y almacenamiento seguro |
| Lógica | Antivirus o EDR | Protección de estaciones y detección de comportamiento sospechoso |
| Lógica | Actualizaciones | Parches periódicos de sistemas operativos y aplicaciones |
| Lógica | Gestión de contraseñas | Contraseñas robustas, renovación basada en riesgo y autenticación reforzada |
| Lógica | Políticas de usuarios | Alta, modificación, suspensión y baja formal de cuentas |
| Lógica | Segmentación de red | Separar usuarios, servidores, invitados y administración |
| Lógica | Cifrado | Proteger canales HTTPS y datos sensibles según alcance técnico |
| Lógica | Copias de seguridad | Respaldo periódico, pruebas de restauración y almacenamiento protegido |
| Lógica | Registro de eventos | Trazabilidad de accesos y cambios relevantes |
| Lógica | Gestión de vulnerabilidades | Inventario de servicios, revisión de configuraciones y corrección priorizada |

## 2.4. Tabla activo–amenaza–vulnerabilidad–impacto–control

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

# 3. Gestión del riesgo, amenazas y vulnerabilidades

## 3.1. Amenazas internas y externas

### Amenazas internas

- Usuario negligente que usa credenciales débiles o abre enlaces fraudulentos.
- Cuenta compartida que impide atribuir acciones a una persona.
- Error humano en la carga, modificación o eliminación de registros.
- Privilegios excesivos que amplían el impacto de un error o un uso indebido.
- Usuario interno malintencionado que consulta o modifica información fuera de su función.
- Configuración insegura realizada por falta de revisión técnica.
- Pérdida o robo de equipos con sesiones abiertas.
- Incumplimiento de políticas de uso y custodia.

### Amenazas externas

- Malware y ransomware dirigido a estaciones o servidores.
- Phishing para obtener credenciales administrativas o clínicas.
- Acceso no autorizado desde Internet o redes inalámbricas.
- Interceptación en una red inalámbrica mal configurada.
- Ataques automatizados contra el portal de citas o servicios expuestos.
- Ataques contra la base de datos por credenciales débiles o aplicaciones vulnerables.
- Fallas o interrupciones de proveedores de Internet o servicios en la nube.
- Competidores o actores oportunistas interesados en información de la organización.

## 3.2. Perfiles de atacantes

| Perfil | Motivación probable | Capacidades o comportamiento | Exposición en el caso |
|---|---|---|---|
| Usuario interno negligente | Conveniencia o desconocimiento | Reutiliza contraseñas, comparte equipos o abre enlaces engañosos | Alta |
| Usuario interno malintencionado | Beneficio personal, venganza o intención de alterar datos | Abusa de permisos legítimos o evita controles | Media |
| Atacante externo | Obtención de datos o interrupción | Explota servicios expuestos, credenciales robadas o vulnerabilidades | Alta |
| Ciberdelincuente | Extorsión o venta de datos | Usa phishing, malware y automatización | Alta |
| Bot automatizado | Búsqueda masiva de vulnerabilidades | Realiza conexiones repetidas y prueba credenciales o rutas conocidas | Alta |
| Competidor desleal | Acceso a información estratégica | Puede intentar ingeniería social o acceso indebido | Baja a media |
| Actor oportunista | Aprovechamiento de errores visibles | Prueba contraseñas, dispositivos o configuraciones conocidas | Media |

## 3.3. Matriz básica de riesgos

Escala cualitativa:

- Probabilidad: Baja 1, Media 2, Alta 3.
- Impacto: Bajo 1, Medio 2, Alto 3.
- Nivel: producto de probabilidad e impacto. Bajo 1 a 2, Medio 3 a 4, Alto 6 a 9.

| ID | Activo afectado | Amenaza | Vulnerabilidad | Probabilidad | Impacto | Nivel | Tratamiento recomendado |
|---|---|---:|---|---:|---:|---:|---|
| R01 | Historia clínica | Acceso no autorizado | Permisos excesivos | 2 | 3 | 6, Alto | Mínimo privilegio, autenticación reforzada y auditoría |
| R02 | Base de datos central | Pérdida o cifrado por ransomware | Copias insuficientes o no probadas | 2 | 3 | 6, Alto | Respaldo protegido, separación lógica y pruebas de restauración |
| R03 | Credenciales administrativas | Phishing | Ausencia de autenticación reforzada | 3 | 3 | 9, Alto | Capacitación, autenticación reforzada y alertas |
| R04 | Red interna | Propagación de malware | Falta de segmentación | 2 | 3 | 6, Alto | VLAN, filtrado, protección de endpoints y monitoreo |
| R05 | Aplicación web | Ataque mediante formularios o API | Validación insuficiente | 2 | 3 | 6, Alto | Validación de entradas y controles de desarrollo seguro |
| R06 | Resultados de laboratorio | Modificación de registros | Falta de trazabilidad o integridad | 1 | 3 | 3, Medio | Firmado o auditoría de cambios y revisión por roles |
| R07 | Red Wi-Fi | Acceso no autorizado | WPA débil o clave compartida | 2 | 2 | 4, Medio | WPA2 o WPA3, aislamiento de invitados y revisión periódica |
| R08 | Equipos de cómputo | Malware | Sistemas sin actualizar | 3 | 2 | 6, Alto | Parches, protección de endpoints y control de aplicaciones |
| R09 | Copias de seguridad | Borrado por usuario o malware | Acceso de cuentas administrativas | 2 | 3 | 6, Alto | Acceso restringido, cifrado y separación de respaldos |
| R10 | Servicios críticos | Interrupción de Internet o electricidad | Dependencias no documentadas | 2 | 2 | 4, Medio | Procedimientos de continuidad y alternativas operativas |
| R11 | Área técnica | Acceso físico no autorizado | Control de ingreso débil | 1 | 3 | 3, Medio | Registro de acceso, llaves controladas y supervisión |
| R12 | Equipos móviles | Robo o pérdida | Falta de bloqueo o cifrado | 1 | 2 | 2, Bajo | Bloqueo automático, cifrado y borrado administrativo |

La matriz completa se presenta también en formato de soporte en `evidencias/matriz-riesgos.csv`.

## 3.4. Priorización y tratamiento de riesgos

### Atención inmediata

Las acciones siguientes deben atenderse antes de ampliar otros proyectos tecnológicos:

1. Proteger las cuentas administrativas y de acceso clínico mediante autenticación reforzada y gestión de sesiones.
2. Implementar respaldo protegido y probar el proceso de restauración.
3. Aplicar mínimo privilegio a la base de datos y a las aplicaciones.
4. Actualizar sistemas operativos y aplicaciones.
5. Segmentar la red y proteger los equipos frente a malware.
6. Revisar controles de acceso a la aplicación web y validar entradas.

La prioridad se basa en el nivel Alto y en la posibilidad de afectar simultáneamente confidencialidad, integridad o disponibilidad.

### Controles preventivos

- Capacitación sobre phishing e ingeniería social.
- Contraseñas robustas y cuentas individuales.
- Segmentación y cifrado inalámbrico.
- Revisión periódica de permisos.
- Políticas de uso aceptable y gestión de dispositivos móviles.
- Actualización y gestión de vulnerabilidades.

### Controles correctivos

- Revocación inmediata de cuentas comprometidas.
- Restauración de datos desde respaldos verificados.
- Corrección de permisos excesivos y configuraciones inseguras.
- Eliminación de malware y revisión de la causa raíz.
- Recuperación de registros alterados mediante copias o auditorías.

### Controles de monitoreo

- Registro de inicios de sesión y cambios de privilegios.
- Revisión periódica de alertas de seguridad y eventos críticos.
- Monitoreo de disponibilidad de servicios.
- Registro de conexiones inalámbricas y actividades administrativas.
- Revisión periódica de la matriz de riesgos y de incidentes.

## Conclusiones de la Entrega 01

La Clínica Integral Amazónica del Sur requiere una protección diferenciada según la criticidad de sus activos. La historia clínica, los resultados de laboratorio, las credenciales, el servidor de aplicaciones, la base de datos y las copias de seguridad presentan el mayor interés por la sensibilidad y la continuidad del servicio.

Los riesgos de mayor prioridad están asociados al robo de credenciales administrativas, la propagación de malware, el acceso no autorizado a la base de datos, los fallos de respaldo y las vulnerabilidades de la aplicación web. Su tratamiento debe combinar controles físicos, técnicos, administrativos y de monitoreo.

La organización puede iniciar un esquema de seguridad basado en ISO/IEC 27001 e ISO/IEC 27002, el marco de ciberseguridad del NIST y prácticas de gestión de riesgos. Las decisiones deben quedar documentadas y revisarse periódicamente, manteniendo siempre pruebas y intervenciones dentro de entornos controlados o autorizados.

## Referencias conceptuales

International Organization for Standardization. (2022). ISO/IEC 27001:2022: Information security, cybersecurity and privacy protection — Information security management systems — Requirements.

International Organization for Standardization. (2022). ISO/IEC 27002:2022: Information security, cybersecurity and privacy protection — Information security controls.

National Institute of Standards and Technology. (2018). Framework for Improving Critical Infrastructure Cybersecurity, versión 1.1.

Universidad Estatal Amazónica. (2026). Guía de Prácticas del Componente Práctico-Experimental: Guía de Prácticas #01, Seguridad Informática.
