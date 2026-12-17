# 02. Inventario y clasificación de activos CID

## Escala y criterios

Los valores **C, I y D** usan una escala de 1 a 3: 1 = bajo, 2 = medio y 3 = alto. La suma es `C + I + D`.

| Total | Criticidad |
|---:|---|
| 8–9 | 🔴 Crítico |
| 6–7 | 🟠 Alto |
| 4–5 | 🟡 Medio |
| 3 | 🟢 Bajo |

Las valoraciones son **⚪ juicios iniciales del analista** sobre el escenario ficticio, no mediciones técnicas. Los activos, propietarios funcionales y ubicaciones son **🟣 generados**.

## Inventario

| ID | Categoría | Activo | Propietario funcional | C | I | D | Total | Criticidad | Justificación | Origen |
|:-:|---|---|---|:-:|:-:|:-:|:-:|---|---|---|
| ACT-01 | Información sensible | Historia clínica | Dirección médica | 3 | 3 | 3 | 9 | 🔴 Crítico | Su divulgación, alteración o ausencia puede afectar privacidad y atención. | 🟣 / ⚪ |
| ACT-02 | Información sensible | Identificación de pacientes | Admisión | 3 | 3 | 2 | 8 | 🔴 Crítico | Vincula los registros con una persona y debe mantenerse exacta y restringida. | 🟣 / ⚪ |
| ACT-03 | Información sensible | Citas médicas | Admisión y especialidades | 2 | 3 | 2 | 7 | 🟠 Alto | Una modificación puede causar errores de agenda o retrasos. | 🟣 / ⚪ |
| ACT-04 | Información sensible | Resultados de laboratorio | Laboratorio | 3 | 3 | 3 | 9 | 🔴 Crítico | Requieren privacidad, exactitud y disponibilidad oportuna. | 🟣 / ⚪ |
| ACT-05 | Autenticación | Cuentas y credenciales de usuarios | Soporte TIC | 3 | 3 | 3 | 9 | 🔴 Crítico | El uso indebido puede exponer datos y dificulta atribuir acciones. | 🟣 / ⚪ |
| ACT-06 | Aplicación web | Sistema de citas y gestión clínica | Dirección tecnológica | 2 | 3 | 3 | 8 | 🔴 Crítico | Es la interfaz de procesos clínicos y administrativos. | 🟣 / ⚪ |
| ACT-07 | Servidores | Servidor de aplicaciones | Soporte TIC | 2 | 3 | 3 | 8 | 🔴 Crítico | Su indisponibilidad puede interrumpir servicios dependientes. | 🟣 / ⚪ |
| ACT-08 | Bases de datos | Base de datos central | Soporte TIC | 3 | 3 | 3 | 9 | 🔴 Crítico | Centraliza información sensible y registros de operación. | 🟣 / ⚪ |
| ACT-09 | Equipos | Estaciones de trabajo | Áreas usuarias | 2 | 3 | 2 | 7 | 🟠 Alto | Acceden a los sistemas y pueden ser punto de entrada de malware. | 🟣 / ⚪ |
| ACT-10 | Dispositivos móviles | Móviles autorizados | Usuarios autorizados | 3 | 3 | 2 | 8 | 🔴 Crítico | La pérdida de un dispositivo puede exponer sesiones o datos temporales. | 🟣 / ⚪ |
| ACT-11 | Redes LAN/Wi-Fi | Red LAN corporativa | Soporte TIC | 2 | 3 | 3 | 8 | 🔴 Crítico | Conecta áreas y servicios centrales; una falla tiene alcance amplio. | 🟣 / ⚪ |
| ACT-12 | Redes LAN/Wi-Fi | Wi-Fi institucional | Soporte TIC | 2 | 3 | 2 | 7 | 🟠 Alto | Permite acceso inalámbrico a dispositivos autorizados. | 🟣 / ⚪ |
| ACT-13 | Redes LAN/Wi-Fi | Wi-Fi de invitados | Administración y Soporte TIC | 1 | 2 | 2 | 5 | 🟡 Medio | Debe evitar que visitantes alcancen recursos internos. | 🟣 / ⚪ |
| ACT-14 | Redes LAN/Wi-Fi | Firewall/router | Soporte TIC | 2 | 3 | 3 | 8 | 🔴 Crítico | Sus reglas condicionan el acceso externo y la separación de redes. | 🟣 / ⚪ |
| ACT-15 | Servidores / recuperación | Copias de seguridad | Soporte TIC | 3 | 3 | 3 | 9 | 🔴 Crítico | Son esenciales para recuperar información ante pérdida o cifrado. | 🟣 / ⚪ |
| ACT-16 | Información / monitoreo | Registro de eventos | Administración y Soporte TIC | 3 | 3 | 2 | 8 | 🔴 Crítico | Facilita investigar accesos y cambios; debe protegerse contra alteración. | 🟣 / ⚪ |
| ACT-17 | Autenticación | Credenciales privilegiadas | Dirección y Soporte TIC | 3 | 3 | 3 | 9 | 🔴 Crítico | Sus privilegios podrían ampliar el impacto de una cuenta comprometida. | 🟣 / ⚪ |
| ACT-18 | Nube | Correo institucional en la nube | Administración | 2 | 2 | 2 | 6 | 🟠 Alto | Apoya coordinación; el escenario excluye historias clínicas de este servicio. | 🟣 / ⚪ |

El inventario tabular para hojas de cálculo está en `inventario-activos.csv`. La convención de procedencia está explicada en `05_registro_procedencia_datos.md`.
