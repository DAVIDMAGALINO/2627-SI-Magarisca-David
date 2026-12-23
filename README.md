# 2627-SI-Magarisca-David — Seguridad Informática (`UEA-L-UFPTI-015`)

Repositorio base para desarrollar la **Guía de Prácticas #01** de la asignatura **Seguridad Informática (`UEA-L-UFPTI-015`)** de la **Universidad Estatal Amazónica (UEA)** mediante cuatro entregas parciales e incrementales.

## Estado del proyecto

- **Fase actual:** Entrega 01 desarrollada y video de exposición grabado y enlazado; quedan pendientes la revisión final, validar el acceso y entregar al docente.
- **Avance técnico:** El trabajo realizado hasta ahora es documental y conceptual. No se han ejecutado pruebas sobre sistemas.
- **Organización del caso de estudio:** Clínica Integral Amazónica del Sur, organización ficticia.
- **Modalidad:** Individual (1 integrante):
  - David Fernando Magarisca Lino.
- **Guía oficial:** [`guia/Guia_Practicas_01_Seguridad_Informatica.pdf`](guia/Guia_Practicas_01_Seguridad_Informatica.pdf).
- **Documento de configuración:** [`guia/INSTRUCCIONES_BASE_ESTUDIANTES.md`](guia/INSTRUCCIONES_BASE_ESTUDIANTES.md).
- **Guía paso a paso:** [`guia/GUIA_PASO_A_PASO_ENTREGA_01.md`](guia/GUIA_PASO_A_PASO_ENTREGA_01.md).

## Estructura del proyecto

El repositorio separa la guía de trabajo de las cuatro entregas. La primera contiene los productos ya elaborados; las siguientes conservan sus carpetas preparadas para incorporar el trabajo cuando se realicen.

```text
2627-SI-Magarisca-David/
├── README.md
├── guia/
│   ├── Guia_Practicas_01_Seguridad_Informatica.pdf
│   ├── INSTRUCCIONES_BASE_ESTUDIANTES.md
│   └── GUIA_PASO_A_PASO_ENTREGA_01.md
└── entregas/
    ├── README.md
    ├── entrega-01-fundamentos-y-riesgos/
    │   ├── README.md
    │   ├── documento/
    │   │   ├── INFORME_ENTREGA_01.md / .pdf
    │   ├── evidencias/
    │   │   ├── contexto, inventario de activos y clasificación CID
    │   │   ├── diagramas del entorno (fuentes editables y vistas previas)
    │   │   ├── controles, matriz de riesgos y archivos CSV
    │   │   └── registro de procedencia de datos
    │   ├── guion-video/
    │   │   ├── GUION_EXPOSICION_AVANCE_01.md
    │   │   └── NOTAS_BASE_VIDEO.md
    │   └── presentacion/
    │       ├── DIAPOSITIVAS_AVANCE_01.md / .pdf (contenido del PowerPoint)
    │       ├── PRESENTACION_ENTREGA_01.pptx
    │       └── NOTAS_BASE_PRESENTACION.md
    ├── entrega-02-seguridad-web/
    │   ├── README.md
    │   ├── documento/
    │   ├── evidencias/
    │   ├── guion-video/
    │   └── presentacion/
    ├── entrega-03-seguridad-bases-datos/
    │   ├── README.md
    │   ├── documento/
    │   ├── evidencias/
    │   ├── guion-video/
    │   └── presentacion/
    └── entrega-04-redes-y-propuesta-final/
        ├── README.md
        ├── documento/
        ├── evidencias/
        ├── guion-video/
        └── presentacion/
```

### Acceso rápido a la Entrega 01

- [Índice y estado de la entrega](entregas/entrega-01-fundamentos-y-riesgos/README.md)
- [Informe final (Markdown)](entregas/entrega-01-fundamentos-y-riesgos/documento/INFORME_ENTREGA_01.md) · [PDF](entregas/entrega-01-fundamentos-y-riesgos/documento/INFORME_ENTREGA_01.pdf)
- [Inventario y clasificación de activos](entregas/entrega-01-fundamentos-y-riesgos/evidencias/02_inventario_y_clasificacion_activos_cid.md) · [CSV](entregas/entrega-01-fundamentos-y-riesgos/evidencias/inventario-activos.csv)
- [Controles y matriz de riesgos](entregas/entrega-01-fundamentos-y-riesgos/evidencias/04_tablas_controles_y_matriz_riesgos.md) · [CSV](entregas/entrega-01-fundamentos-y-riesgos/evidencias/matriz-riesgos.csv)
- [Diagrama inicial del entorno (PNG)](entregas/entrega-01-fundamentos-y-riesgos/evidencias/03_diagrama_general_entorno_inicial.png) · [SVG](entregas/entrega-01-fundamentos-y-riesgos/evidencias/03_diagrama_general_entorno_inicial.svg) · [editable draw.io](entregas/entrega-01-fundamentos-y-riesgos/evidencias/03_diagrama_general_entorno_inicial.drawio) · [Markdown](entregas/entrega-01-fundamentos-y-riesgos/evidencias/03_diagrama_general_entorno_inicial.md)
- [Presentación PowerPoint](entregas/entrega-01-fundamentos-y-riesgos/presentacion/PRESENTACION_ENTREGA_01.pptx) · [PDF](entregas/entrega-01-fundamentos-y-riesgos/presentacion/DIAPOSITIVAS_AVANCE_01.pdf) · [guion de exposición](entregas/entrega-01-fundamentos-y-riesgos/guion-video/GUION_EXPOSICION_AVANCE_01.md)
- [Video de exposición en Microsoft Stream](<https://ueaeduec-my.sharepoint.com/:v:/r/personal/df_magariscal_uea_edu_ec/_layouts/15/stream.aspx?id=%2Fpersonal%2Fdf_magariscal_uea_edu_ec%2FDocuments%2FGrabaciones%2FReuni%C3%B3n%20con%20MAGARISCA%20LINO%20DAVID%20FERNANDO-20261223_104036-Grabaci%C3%B3n%20de%20la%20reuni%C3%B3n.mp4&share=cQpHuxIig2e-TqowrV1b5qdIEgUDiQk-8J1njVHLjGVPUk5oBw&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D>)
- [Índice de las cuatro entregas](entregas/README.md)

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
- [x] Desarrollar el informe, la presentación y las evidencias de la Entrega 01 (secciones 1, 2 y 3).
- [x] Grabar el video de exposición e incorporar su enlace en la entrega.
- [ ] Revisar los archivos finales, confirmar que el docente pueda acceder al video y completar la entrega.
- [ ] Completar la Entrega 02: sección 4.
- [ ] Completar la Entrega 03: sección 5.
- [ ] Completar la Entrega 04: secciones 6 a 9.
- [ ] Revisar el grafo inicial de Graphify.

## Formato incremental

Cada entrega acumulará el trabajo anterior y tendrá:

- `documento/`: informe de avance o informe final en formato UEA.
- `presentacion/`: diapositivas de apoyo.
- `guion-video/`: guion cronometrado.
- `evidencias/`: diagramas, matrices, scripts y capturas.

Las carpetas de las Entregas 02, 03 y 04 están preparadas, pero su contenido técnico aún está pendiente. Toda práctica futura debe limitarse a escenarios propios, simulados o expresamente autorizados.
