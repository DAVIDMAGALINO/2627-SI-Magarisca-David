# 01. Contexto de la organización y procedencia

## Identificación del caso

**Clínica Integral Amazónica del Sur** es una organización completamente ficticia, creada para este ejercicio. No representa a una clínica real ni utiliza datos internos, personas, direcciones, RUC, direcciones IP o configuraciones de una entidad existente.

| Elemento | Escenario utilizado | Procedencia |
|---|---|---|
| Actividad | Atención ambulatoria, consulta externa, laboratorio y farmacia | 🟣 Generado |
| Tamaño | Aproximadamente 40 usuarios internos | 🟣 Generado |
| Personal TIC | Equipo pequeño de 3 personas, supuesto para el ejercicio | 🟣 Generado |
| Áreas | Admisión, medicina, enfermería, laboratorio, farmacia, administración y soporte TIC | 🟣 Generado |
| Servicios | Solicitud de citas, gestión clínica, consulta de resultados y procesos administrativos | 🟣 Generado |
| Sistemas | Aplicación web, servidor de aplicaciones, base de datos central, autenticación, correo en la nube y dispositivos de usuario | 🟣 Generado |
| Conectividad | LAN, Wi-Fi institucional, red de invitados, firewall/router e Internet | 🟣 Generado |
| Necesidades | Privacidad de información clínica, exactitud de resultados, acceso por función y continuidad | 🟣 Generado / ⚪ Juicio del analista |

## Procesos y dependencias

1. Admisión recibe una solicitud, valida la identidad y registra una cita.
2. El personal clínico consulta información necesaria para la atención.
3. Laboratorio registra resultados y los remite al personal autorizado.
4. Farmacia y administración consultan la información que necesitan para sus funciones.
5. Soporte TIC administra cuentas, dispositivos, red, respaldos y registros.

La interrupción o alteración de la plataforma podría retrasar procesos, requerir procedimientos manuales o afectar la confidencialidad y confiabilidad de los datos. Estos efectos son escenarios de análisis, no incidentes ocurridos.

## Supuestos del estado inicial para valorar riesgos

Los siguientes puntos son **🟣 supuestos generados** para construir un escenario conservador y coherente; no describen controles observados:

- Se asume un firewall/router básico y autenticación por usuario y contraseña.
- No se asume MFA en las cuentas privilegiadas ni una revisión periódica completa de permisos.
- Se asumen respaldos periódicos, pero sin evidencia de aislamiento ni de pruebas de restauración.
- No se asume monitoreo centralizado y revisado de eventos.
- La separación de la red de invitados y el control entre segmentos requieren validación.
- El correo institucional se aloja en un servicio de nube; para este escenario no almacena historias clínicas.

Las medidas indicadas en el informe son **propuestas**. No deben describirse como ya implantadas ni como resultados de una auditoría técnica.

## Convención de procedencia

| Etiqueta | Uso en este proyecto |
|---|---|
| 🟢 Público verificado | Información tomada de una fuente pública que se cita. No se asigna esta etiqueta a datos de la clínica ficticia. |
| 🟣 Generado | Nombre, tamaño, estructura, activos, servicios, arquitectura y debilidades de escenario inventados con fines académicos. |
| 🟢🟣 Mixto | Se usa únicamente cuando un hecho público y una parte generada se distinguen expresamente. |
| ⚪ Juicio del analista | Valoración CID, probabilidad, impacto, nivel de riesgo, prioridad y selección de tratamiento. |

## Fuentes públicas usadas para el marco

- NIST CSF 2.0: publicación y funciones del marco, fuente oficial NIST (🟢).
- ISO/IEC 27001:2022 e ISO/IEC 27002:2022: referencias normativas citadas en la bibliografía (🟢).
- CIS Critical Security Controls v8.1: referencia pública del catálogo e Implementation Groups (🟢).
- Requisitos y fechas de la actividad: guía de preparación proporcionada para la asignatura (🟢).

La lista completa de fuentes y enlaces se encuentra en `05_registro_procedencia_datos.md`.
