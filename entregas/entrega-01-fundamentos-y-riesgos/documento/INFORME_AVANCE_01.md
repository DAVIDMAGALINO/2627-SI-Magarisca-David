# Informe de avance 01

## Seguridad informática: fundamentos, entorno organizacional y gestión de riesgos

**Universidad:** Universidad Estatal Amazónica  
**Asignatura:** Seguridad Informática (`UEA-L-UFPTI-015`)  
**Práctica:** Guía de Prácticas #01  
**Estudiante(s):** [Completar nombre(s)]  
**Docente:** [Completar]  
**Fecha:** [Completar]  
**Caso:** Clínica Integral Amazónica del Sur (organización ficticia)

> **Alcance y procedencia:** este es un modelo académico. Los datos de la clínica, su estructura y su arquitectura son generados (🟣); las valoraciones de activos y riesgos son juicios del analista (⚪); los estándares citados son fuentes públicas (🟢). No se realizaron escaneos ni pruebas sobre sistemas.

## Resumen

Este avance desarrolla las secciones 1, 2 y 3 de la práctica mediante una clínica ambulatoria ficticia. Se caracterizan procesos, usuarios y servicios, se clasifican 18 activos con valores de confidencialidad, integridad y disponibilidad, y se propone un diagrama inicial con supuestos y brechas explícitos. Los fundamentos de seguridad se relacionan con ISO/IEC 27001:2022, ISO/IEC 27002:2022, NIST CSF 2.0 y CIS Controls v8.1. La matriz valora 12 riesgos en una escala 5 × 5 y prioriza cuentas privilegiadas, respaldos, propagación de malware, información clínica y aplicación web. Las estimaciones son iniciales y requieren validación; no son mediciones ni evidencia de incidentes reales.

## 1. Introducción

Las organizaciones que brindan atención ambulatoria dependen de información exacta, protegida y accesible para coordinar sus actividades. Un control de acceso inadecuado puede exponer datos sensibles; una modificación no trazable puede reducir la confiabilidad de un resultado; una interrupción puede retrasar citas y procesos de atención. Por ello, el análisis relaciona activos, amenazas, debilidades y medidas de tratamiento, en vez de tratar la seguridad como una lista aislada de herramientas.

El NIST Cybersecurity Framework (CSF) 2.0 organiza los resultados de ciberseguridad en las funciones Govern, Identify, Protect, Detect, Respond y Recover (NIST, 2024). ISO/IEC 27001:2022 orienta la gestión sistemática de riesgos de seguridad de la información; ISO/IEC 27002:2022 ofrece controles de referencia que deben seleccionarse según el contexto (International Organization for Standardization [ISO], 2022a, 2022b). CIS Controls v8.1 aporta salvaguardas priorizadas y grupos de implementación para organizaciones con distintos niveles de recursos (Center for Internet Security [CIS], s. f.).

El caso **Clínica Integral Amazónica del Sur** es ficticio. Se creó un escenario verosímil y conservador sin usar datos de una institución real, nombres de pacientes, direcciones, RUC ni configuraciones internas. En consecuencia, la información operativa no se presenta como pública o verificada. La metodología de etiquetado y su registro de procedencia se documentan en `evidencias/05_registro_procedencia_datos.md`.

## 2. Objetivos

### Objetivo general

Caracterizar el entorno y los activos de una organización ficticia, aplicar fundamentos y marcos de seguridad, y priorizar riesgos con tratamientos justificables.

### Objetivos específicos

1. Describir procesos, usuarios, sistemas y conectividad del escenario.
2. Inventariar y clasificar activos por confidencialidad, integridad y disponibilidad.
3. Relacionar principios y estándares con controles adecuados al caso.
4. Estimar probabilidad e impacto para una matriz 5 × 5 y justificar prioridades.
5. Mantener trazabilidad entre datos generados, fuentes públicas y juicios del analista.

## 3. Desarrollo: escenario y procedimiento

### 3.1 Escenario organizacional

La clínica se modela como un centro ambulatorio con aproximadamente 40 usuarios internos y un pequeño equipo TIC de tres personas. Sus siete áreas funcionales son admisión, medicina, enfermería, laboratorio, farmacia, administración y soporte TIC. Los servicios considerados son solicitud de citas, gestión clínica, consulta de resultados y procesos administrativos.

La arquitectura conceptual incluye una aplicación web, un servidor de aplicaciones, una base de datos central, estaciones de trabajo, dispositivos móviles autorizados, una LAN, Wi-Fi institucional, Wi-Fi de invitados, un firewall/router y correo institucional en la nube. El escenario supone que el servicio de correo se usa para coordinación y no almacena historias clínicas.

El inventario también contempla controles iniciales hipotéticos: filtrado básico en el perímetro y autenticación mediante usuario y contraseña. No se asumen MFA para cuentas privilegiadas, segmentación formal, aislamiento validado de invitados, respaldo aislado con restauración probada ni revisión central de eventos. Estas brechas son supuestos generados para analizar riesgos, no hallazgos de una auditoría.

### 3.2 Procedimiento

1. Se delimitó el trabajo a las secciones 1, 2 y 3; no se ejecutan pruebas técnicas en este avance.
2. Se definió una organización ficticia y se marcó como generado cada dato operativo.
3. Se identificaron activos, propietarios funcionales y necesidades CID.
4. Se asignaron valores CID de 1 a 3 y criticidad por suma.
5. Se planteó una línea base de controles y brechas, diferenciando supuestos de propuestas.
6. Se identificaron escenarios de amenaza y vulnerabilidad y se estimó P e I de 1 a 5.
7. Se calculó `NR = P × I`, se ubicaron los riesgos en un mapa de calor y se justificaron tratamientos y horizontes.
8. Se contrastaron referencias de control con fuentes públicas; la relación entre estándar y medida se presenta como correspondencia orientativa.

## 4. Resultados

### 4.1 Organización, activos y diagrama

La clínica depende de la continuidad de citas, consulta clínica, laboratorio, farmacia y administración. Una secuencia ilustrativa muestra la dependencia: solicitud de cita → verificación en admisión → consulta clínica → registro y consulta de resultados. Si los datos se exponen, alteran o dejan de estar disponibles, el impacto puede extenderse desde una cuenta individual hasta varios procesos.

Se inventariaron **18 activos** que abarcan información sensible, equipos, servidores, bases de datos, aplicaciones web, autenticación, redes LAN/Wi-Fi, dispositivos móviles y un servicio de nube. La clasificación más alta se asignó a historias clínicas, resultados de laboratorio, credenciales privilegiadas, base de datos y copias de seguridad.

La escala CID es 1 = baja, 2 = media y 3 = alta. El total se interpreta como criticidad inicial: 8–9 crítico, 6–7 alto, 4–5 medio y 3 bajo. La asignación es un juicio analítico, no una valoración validada por propietarios reales.

| Activo ilustrativo | C | I | D | Motivo de prioridad |
|---|:-:|:-:|:-:|---|
| Historia clínica | 3 | 3 | 3 | Información sensible, exactitud asistencial y consulta autorizada. |
| Resultados de laboratorio | 3 | 3 | 3 | Privacidad, exactitud y oportunidad. |
| Cuentas privilegiadas | 3 | 3 | 3 | Un compromiso podría ampliar el alcance de una intrusión. |
| Base de datos central | 3 | 3 | 3 | Concentra información clínica y administrativa. |
| Copias de seguridad | 3 | 3 | 3 | Son clave para recuperar operación y datos. |

El inventario completo, con ID, categoría, propietario, justificación, puntaje y procedencia, está en [02_inventario_y_clasificacion_activos_cid.md](../evidencias/02_inventario_y_clasificacion_activos_cid.md) y [inventario-activos.csv](../evidencias/inventario-activos.csv). El diagrama inicial y editable está en [03_diagrama_general_entorno_inicial.md](../evidencias/03_diagrama_general_entorno_inicial.md) y [03_diagrama_general_entorno_inicial.drawio](../evidencias/03_diagrama_general_entorno_inicial.drawio).

### 4.2 Fundamentos, estándares y controles

Confidencialidad, integridad y disponibilidad orientan la protección de los datos; autenticación y autorización limitan el acceso; trazabilidad y no repudio requieren identidades individuales y registros protegidos; continuidad requiere preparación de recuperación. Las medidas se proponen, no se afirman como implementadas.

| Necesidad del caso | Ejemplo de control | Referencia orientativa |
|---|---|---|
| Controlar quién accede | Cuentas individuales, MFA privilegiada y mínimo privilegio | ISO/IEC 27002 5.16–5.18; NIST CSF PR.AA-01/03/05; CIS Controls 5 y 6 |
| Recuperar datos | Copias protegidas, separadas y restauración probada | ISO/IEC 27002 8.13; NIST CSF PR.DS-11; CIS 11.2 |
| Investigar cambios | Registro protegido, revisión y alertas | ISO/IEC 27002 8.15–8.16; NIST CSF DE.CM-01; CIS 8.2 |
| Reducir exposición | Gestión de vulnerabilidades y parches | ISO/IEC 27002 8.8; NIST CSF PR.PS-02; CIS Control 7 |
| Limitar movimiento | Separar red interna y red de invitados | ISO/IEC 27002 8.22; NIST CSF PR.IR-01; CIS Control 12 |

ISO/IEC 27001 se usa como referencia de gestión de riesgos, tratamiento, responsabilidades y revisión; ISO/IEC 27002 orienta la selección de controles. NIST CSF 2.0 ofrece un ciclo integral: Govern, Identify, Protect, Detect, Respond y Recover. CIS Controls v8.1 se usa como referencia complementaria. No se declara nivel IG1 ni se atribuye ese nivel a salvaguardas específicas sin verificarlo en el catálogo oficial completo.

La tabla de controles completa, diez medidas físicas y lógicas, amenazas y perfiles hipotéticos, justificaciones, riesgos asociados y límites de aplicación se encuentra en [04_tablas_controles_y_matriz_riesgos.md](../evidencias/04_tablas_controles_y_matriz_riesgos.md). Se relaciona CIS Controls v8.1 a nivel de control; no se afirma que todas las salvaguardas citadas correspondan a IG1, porque esa asignación específica requiere verificarse en el catálogo oficial completo.

### 4.3 Gestión de riesgos y priorización

La probabilidad y el impacto se estiman cualitativamente de 1 a 5. El nivel es el producto `P × I`: crítico 16–25, alto 10–15, moderado 5–9 y bajo 1–4. Para cada riesgo se documenta el activo, amenaza, vulnerabilidad, tratamiento, plazo y procedencia.

| Prioridad | Riesgo | P × I | Tratamiento principal |
|---|---|:-:|---|
| 1 | R-02: ransomware y pérdida de datos por respaldo no aislado/probado | 4 × 5 = 20, crítico | Separar copias, restringir borrado y probar restauración. |
| 2 | R-03: phishing de una cuenta privilegiada sin MFA | 4 × 5 = 20, crítico | MFA, cuentas administrativas separadas y alertas. |
| 3 | R-04: propagación de malware por falta de segmentación | 4 × 4 = 16, crítico | Segmentar, filtrar flujos y proteger endpoints. |
| 4 | R-08: malware en equipos sin actualizar | 4 × 4 = 16, crítico | Inventario, parches priorizados y protección de endpoints. |
| 5 | R-01: acceso no autorizado a historia clínica por permisos no revisados | 3 × 5 = 15, alto | Mínimo privilegio, recertificación y auditoría. |

La prioridad considera puntuación, posible efecto sobre privacidad y atención, alcance, esfuerzo y facilidad de mitigación. La matriz completa con **12 riesgos**, justificaciones y mapa de calor está en [04_tablas_controles_y_matriz_riesgos.md](../evidencias/04_tablas_controles_y_matriz_riesgos.md) y [matriz-riesgos.csv](../evidencias/matriz-riesgos.csv).

### 4.4 Síntesis de resultados

- **Inventario:** 18 activos en nueve categorías solicitadas; activos clínicos, credenciales y respaldos concentran criticidad.
- **Controles:** se distinguieron controles hipotéticamente presentes, brechas y medidas propuestas.
- **Riesgos:** 4 críticos, 8 altos y 0 moderados/bajos en esta valoración inicial. Esta distribución refleja los escenarios elegidos, no una tasa empírica.
- **Tratamiento:** primero cuentas privilegiadas y recuperación; después segmentación, parches, aplicación, registros, dispositivos y continuidad.
- **Procedencia:** los componentes de la clínica son generados; P/I, CID y prioridad son juicios del analista; marcos y estándares son fuentes públicas.

## 5. Conclusiones parciales

1. La clasificación CID permite explicar por qué la historia clínica, los resultados, las credenciales y las copias requieren protección reforzada.
2. Una cuenta privilegiada comprometida y una recuperación no probada pueden aumentar considerablemente el impacto de incidentes hipotéticos.
3. La prioridad recomendada es proporcional al riesgo: proteger identidades y respaldos, limitar el movimiento entre redes, actualizar equipos y mejorar la trazabilidad.
4. Las relaciones con ISO, NIST y CIS apoyan la justificación, pero no acreditan certificación ni cumplimiento formal.
5. El caso, los puntajes y la arquitectura son supuestos académicos. Antes de aplicar estas medidas en una organización real se requerirían datos autorizados, validación de responsables y evaluación del contexto.

## 6. Referencias

Center for Internet Security. (s. f.). *CIS Critical Security Controls version 8.1*. https://www.cisecurity.org/controls/v8-1

International Organization for Standardization. (2022a). *ISO/IEC 27001:2022 Information security, cybersecurity and privacy protection — Information security management systems — Requirements*. https://www.iso.org/standard/27001

International Organization for Standardization. (2022b). *ISO/IEC 27002:2022 Information security, cybersecurity and privacy protection — Information security controls*. https://www.iso.org/standard/75652.html

National Institute of Standards and Technology. (2024). *The NIST Cybersecurity Framework (CSF) 2.0* (NIST CSWP 29). https://doi.org/10.6028/NIST.CSWP.29

Universidad Estatal Amazónica. (2026). *Guía de Prácticas #01: Seguridad Informática* [Material académico del curso].

## 7. Anexos y evidencias

- [Registro de procedencia de datos](../evidencias/05_registro_procedencia_datos.md)
- [Contexto organizacional](../evidencias/01_contexto_organizacion_fuentes.md)
- [Inventario y clasificación CID](../evidencias/02_inventario_y_clasificacion_activos_cid.md)
- [Diagrama editable](../evidencias/03_diagrama_general_entorno_inicial.drawio)
- [Vista previa del diagrama](../evidencias/03_diagrama_general_entorno_inicial.png)
- [Controles, matriz 5 × 5 y mapa de calor](../evidencias/04_tablas_controles_y_matriz_riesgos.md)
- [Inventario CSV](../evidencias/inventario-activos.csv)
- [Matriz CSV](../evidencias/matriz-riesgos.csv)
