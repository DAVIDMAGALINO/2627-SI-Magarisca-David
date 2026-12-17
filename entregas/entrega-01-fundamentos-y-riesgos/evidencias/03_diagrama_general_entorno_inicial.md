# 03. Diagrama general inicial del entorno

> **Modelo académico generado (🟣); no representa una red real.** El estado inicial es una hipótesis para valorar riesgos. Las líneas continuas muestran servicios o controles asumidos; las notas rojas y las líneas discontinuas señalan brechas o medidas propuestas, no controles ya implantados.

```mermaid
flowchart LR
    PAT[🟣 Pacientes / navegador]
    NET[🟢 Internet público]
    FW[🟣 Firewall-router<br/>supuesto: filtrado básico]
    APP[🟣 Aplicación web<br/>citas y gestión clínica]
    IAM[🟣 Autenticación<br/>usuario y contraseña<br/>MFA privilegiada: no asumida]
    DB[(🟣 Base de datos central)]
    STAFF[🟣 Personal clínico y administrativo]
    LAN[🟣 Red LAN<br/>separación por VLAN: no asumida]
    WIFI[🟣 Wi-Fi institucional]
    GUEST[🟣 Wi-Fi de invitados<br/>aislamiento: no validado]
    LOG[🟣 Registros locales<br/>revisión central: no asumida]
    BACKUP[(🟣 Copias periódicas<br/>aislamiento/prueba: no asumidos)]
    CLOUD[🟣 Correo institucional<br/>nube; sin historias clínicas]
    SEG[⚪ Propuesta: segmentación y aislamiento de invitados]
    MFA[⚪ Propuesta: MFA y mínimo privilegio]
    TEST[⚪ Propuesta: respaldo separado, restauración probada y monitoreo]

    PAT --> NET --> FW --> APP
    APP --> IAM
    APP --> DB
    STAFF --> LAN --> APP
    STAFF --> WIFI --> APP
    GUEST --> FW
    APP --> LOG
    DB --> BACKUP
    STAFF -. acceso web .-> CLOUD
    SEG -. reduce acceso lateral .-> LAN
    SEG -. aislar .-> GUEST
    MFA -. reforzar .-> IAM
    TEST -. proteger y verificar .-> BACKUP
    TEST -. centralizar/revisar .-> LOG

    classDef assumed fill:#e7f2f1,stroke:#138a85,color:#18303c;
    classDef gap fill:#fbecea,stroke:#c45c55,color:#702d29;
    classDef proposal fill:#fff2da,stroke:#d99a36,color:#513a17;
    class PAT,FW,APP,IAM,DB,STAFF,LAN,WIFI,GUEST,LOG,BACKUP,CLOUD assumed;
    class SEG,MFA,TEST proposal;
    class GUEST gap;
```

## Lectura del modelo

- **Supuestos de estado inicial (🟣):** router/firewall básico, aplicación web, autenticación por contraseña, registros locales y copias periódicas.
- **Brechas no asumidas como resueltas (🟣):** MFA privilegiada, segmentación formal, aislamiento de invitados, copias aisladas y restauración probada, revisión central de eventos.
- **Medidas recomendadas (⚪):** mínimo privilegio, MFA, separación de redes, protección de respaldos y monitoreo.
- **Origen:** información institucional y arquitectura ficticias; el acceso público a Internet y los nombres de estándares son 🟢, pero no describen a la organización.

El archivo editable para diagrams.net/draw.io es `03_diagrama_general_entorno_inicial.drawio`. La representación se apoya en `diagrama-entorno-tecnologico.png` para su vista previa.
