# 2627-SI-Magarisca-David — Seguridad Informática (`UEA-L-UFPTI-015`)

Repositorio base para desarrollar la **Guía de Prácticas #01** de la asignatura **Seguridad Informática (`UEA-L-UFPTI-015`)** de la **Universidad Estatal Amazónica (UEA)** mediante cuatro entregas parciales e incrementales.

## Estado del proyecto

- **Fase actual:** Preparación del entorno base y análisis inicial de la guía.
- **Actividades técnicas:** Aún no ejecutadas. Esta etapa solo prepara la estructura, documentación y memoria persistente.
- **Organización del caso de estudio:** Clínica Integral Amazónica del Sur, organización ficticia definida para desarrollar la Entrega 01.
- **Modalidad:** Grupal (3 integrantes):
  - Chango Alarcón David Hipólito.
  - Castro Moreira Katherine Valeria.
  - Magarisca Lino David Fernando.
- **Guía oficial:** [`guia/Guia_Practicas_01_Seguridad_Informatica.pdf`](guia/Guia_Practicas_01_Seguridad_Informatica.pdf).
- **Documento de configuración:** [`guia/INSTRUCCIONES_BASE_ESTUDIANTES.md`](guia/INSTRUCCIONES_BASE_ESTUDIANTES.md).

## Ficha de la práctica

- **Unidad:** Unidad N.º 4, Seguridad en Redes LAN e Inalámbricas.
- **Título:** Diseño, análisis y evaluación de un esquema integral de seguridad informática para sistemas web, bases de datos y redes LAN e inalámbricas.
- **Duración:** 32 horas.
- **Periodo:** semanas 1 a 15 para el desarrollo; semana 16 para informe y video.
- **Producto final:** informe en formato UEA, exposición o video de 10 a 15 minutos y anexos técnicos.

## Objetivo

Desarrollar una práctica integral que permita caracterizar activos, amenazas y vulnerabilidades; aplicar principios de seguridad en aplicaciones web; evaluar riesgos en bases de datos; diseñar controles LAN e inalámbricos; y presentar una propuesta integral en entornos propios, simulados o autorizados.

## Restricciones éticas y legales

- No realizar escaneos, pruebas, accesos o intervenciones sobre sistemas reales sin autorización expresa.
- Limitar OWASP ZAP, Burp Suite, laboratorios web y herramientas equivalentes a entornos propios o académicamente autorizados.
- No utilizar datos reales sensibles innecesarios; preferir organizaciones ficticias y datos de prueba.
- Documentar alcance, autorización y entorno de ejecución en las evidencias.
- Respetar confidencialidad, integridad, trazabilidad y responsabilidad profesional.

## Actividades y entregas

### Entrega 01: Fundamentos y riesgos

1. **Caracterización del entorno y activos:** organización, usuarios, departamentos, servicios, sistemas, conectividad y necesidades de protección. Inventario y clasificación de activos según confidencialidad, integridad y disponibilidad.
2. **Fundamentos, modelos y estándares:** CIA, autenticación, autorización, trazabilidad, no repudio y continuidad; relación con ISO/IEC 27001, ISO/IEC 27002, NIST, buenas prácticas y políticas internas.
3. **Gestión de riesgos:** amenazas internas y externas, perfiles de atacantes, matriz de probabilidad e impacto y priorización de tratamientos.

### Entrega 02: Seguridad web

4. **Seguridad web:** arquitectura cliente-servidor, superficie de ataque, OWASP, autenticación, sesiones, roles, API, HTTPS, controles de desarrollo seguro y revisión básica con ZAP, Burp Community o listas manuales en laboratorio controlado.

### Entrega 03: Seguridad en bases de datos

5. **Bases de datos:** activos y riesgos, roles y privilegios, mínimo privilegio, revocación, contraseñas, respaldos, restauración, auditoría, prevención de inyección SQL, cifrado, hardening y separación de ambientes.

### Entrega 04: Redes y propuesta final

6. **Redes LAN e inalámbricas:** topología simulada, VLAN, ACL, firewall, punto de acceso, WPA2/WPA3, segmentación de invitados y comparación de configuraciones.
7. **Tráfico y monitoreo:** análisis básico de ARP, ICMP, DNS, HTTP, HTTPS/TLS, DHCP y autenticación con Wireshark o simuladores; interpretación y evidencias de logs.
8. **Propuesta integral:** activos, riesgos, controles físicos y lógicos, web, bases de datos, LAN, Wi-Fi, políticas, monitoreo, respaldo, recuperación y respuesta ante incidentes.
9. **Presentación final:** informe UEA, video de 10 a 15 minutos, diagramas, matrices, capturas, evidencias de simulación y anexos.

## Herramientas recomendadas

- Diagramación: Draw.io, Lucidchart, Visio, PowerPoint o Canva.
- Redes: Cisco Packet Tracer, GNS3, EVE-NG o equivalente.
- Análisis: Wireshark, Wazuh y registros del sistema.
- Seguridad web: OWASP ZAP, Burp Suite Community, navegador o revisión manual.
- Laboratorios web: OWASP Juice Shop, DVWA, WebGoat u otro entorno autorizado.
- Bases de datos: MySQL, PostgreSQL, MariaDB, SQLite o phpMyAdmin.
- Sistemas de práctica: Kali Linux u equivalente, siempre en entorno controlado.

## Hoja de ruta

- [x] Crear y clonar el repositorio base.
- [x] Guardar y analizar el PDF oficial.
- [x] Definir la organización real o ficticia.
- [x] Completar la Entrega 01: secciones 1, 2 y 3.
- [ ] Completar la Entrega 02: sección 4.
- [ ] Completar la Entrega 03: sección 5.
- [ ] Completar la Entrega 04: secciones 6 a 9.
- [ ] Configurar Graphify y el grafo inicial.

## Formato incremental

Cada entrega acumulará el trabajo anterior y tendrá:

- `documento/`: informe de avance en formato UEA.
- `presentacion/`: diapositivas de apoyo.
- `guion-video/`: guion cronometrado.
- `evidencias/`: diagramas, matrices, scripts y capturas.

No se deben crear escenarios técnicos ni seleccionar herramientas específicas hasta que la organización del caso de estudio esté definida.