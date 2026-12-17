# 05. Registro de procedencia de datos

## Datos públicos verificados

| Elemento usado | Procedencia | Fuente |
|---|---|---|
| NIST Cybersecurity Framework 2.0 y sus funciones | 🟢 Público verificado | NIST, publicación CSWP 29, 2024: https://doi.org/10.6028/NIST.CSWP.29 |
| Códigos de subcategoría NIST CSF 2.0 | 🟢 Público verificado | NIST, Core Informative References (XLSX): https://csrc.nist.gov/extensions/nudp/services/json/csf/download?olirids=all |
| Propósito y versión de CIS Critical Security Controls v8.1 | 🟢 Público verificado | CIS Security, página oficial: https://www.cisecurity.org/controls/v8-1 |
| ISO/IEC 27001:2022 | 🟢 Público verificado | ISO, ficha del estándar: https://www.iso.org/standard/27001 |
| ISO/IEC 27002:2022 | 🟢 Público verificado | ISO, ficha del estándar: https://www.iso.org/standard/75652.html |
| Requisitos de la Entrega 01 | 🟢 Público verificado | Guía y rúbrica entregadas para la asignatura; archivo `../../../guia/GUIA_PASO_A_PASO_ENTREGA_01.md`. |

No se han atribuido datos públicos a la clínica, porque la clínica es ficticia.

## Datos generados para el escenario

| Dato generado | Razón de plausibilidad | Etiqueta |
|---|---|---|
| Nombre Clínica Integral Amazónica del Sur | Identifica el caso sin usar una institución existente. | 🟣 |
| Atención ambulatoria, laboratorio y farmacia | Permite analizar confidencialidad, integridad y disponibilidad en procesos coherentes. | 🟣 |
| Aproximadamente 40 usuarios internos y equipo TIC de 3 personas | Supuesto conservador para una organización pequeña; no es un dato observado. | 🟣 |
| Siete áreas funcionales | Agrupa los roles necesarios para explicar el flujo de atención y administración. | 🟣 |
| Aplicación web, servidor, base de datos, LAN, Wi-Fi, firewall y correo en la nube | Arquitectura conceptual para relacionar activos y amenazas; no representa una red real. | 🟣 |
| Existencia de firewall/router y autenticación por contraseña en el estado inicial supuesto | Línea base mínima para identificar brechas y controles que podrían reforzarse. | 🟣 |
| Ausencia asumida de MFA privilegiada, respaldos aislados probados y monitoreo central revisado | Debilidades hipotéticas utilizadas para construir los riesgos; no son hallazgos de auditoría. | 🟣 |

## Juicios del analista

| Valoración | Criterio | Etiqueta |
|---|---|---|
| C, I, D y criticidad de los activos | Consecuencia estimada para la privacidad, exactitud y continuidad del servicio. | ⚪ |
| Probabilidad e impacto de cada riesgo | Escala cualitativa de 1 a 5 y supuestos documentados en la matriz. | ⚪ |
| Tratamiento, prioridad, plazo y responsables sugeridos | Recomendación académica; requiere aceptación y validación de responsables reales. | ⚪ |

## Reglas de generación

1. Se inventan solo los elementos necesarios para completar el caso ficticio; no se presenta la clínica como públicamente verificada.
2. No se incluyen nombres de pacientes o empleados, correos personales, RUC, claves, tokens, direcciones IP reales ni diagramas internos.
3. Los riesgos y controles se describen como posibilidades y propuestas; no se afirma que haya ocurrido un incidente ni que un control esté implantado.
4. Los puntajes son estimaciones, no estadísticas ni resultados de pruebas.
5. Las referencias normativas se separan de los datos generados y se citan como fuentes públicas.
