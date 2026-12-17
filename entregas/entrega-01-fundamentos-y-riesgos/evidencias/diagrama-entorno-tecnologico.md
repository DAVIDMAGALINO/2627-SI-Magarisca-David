# Diagrama anterior — usar el diagrama general inicial vigente

Este diagrama es una versión previa. Para la entrega actual consulta [03_diagrama_general_entorno_inicial.md](03_diagrama_general_entorno_inicial.md), su fuente draw.io y la vista PNG.

# Diagrama general del entorno tecnológico

## Fuente editable

```mermaid
flowchart LR
    P[Pacientes externos]

    subgraph RED_EXTERNA[Acceso externo]
        I[Internet]
    end

    subgraph SEDE[Clínica Integral Amazónica del Sur]
        R[Router / firewall]

        subgraph LAN[Red LAN corporativa]
            ADM[Admisión y recepción]
            MED[Medicina y especialidades]
            ENF[Enfermería]
            LAB[Laboratorio clínico]
            FAR[Farmacia]
            ADMFIN[Administración]
            TI[Soporte TI]
            AUTH[Autenticación centralizada]
            APP[Servidor de aplicaciones]
            DB[(Base de datos central)]
            LOGS[Registro de eventos]
        end

        subgraph WIFI[Red Wi-Fi institucional]
            AP[Punto de acceso]
            MOB[Dispositivos móviles autorizados]
        end

        subgraph INV[Red de invitados]
            GI[Dispositivos de pacientes]
        end

        SEC[Área técnica controlada]
        BK[(Copias de seguridad protegidas)]
    end

    P --> I
    I --> R
    R --> APP
    R --> LAN
    R --> WIFI
    R --> INV

    ADM --> LAN
    MED --> LAN
    ENF --> LAN
    LAB --> LAN
    FAR --> LAN
    ADMFIN --> LAN
    TI --> LAN

    LAN --> APP
    WIFI --> AP
    AP --> MOB
    MOB --> AUTH
    APP --> AUTH
    APP --> DB
    DB --> BK
    APP --> LOGS
    DB --> LOGS
    AUTH --> LOGS

    AP --> LAN
    SEC --> DB
    SEC --> BK

    I -. acceso restringido .-> R
```

## Especificación del diagrama

- Pacientes externos acceden mediante el sistema web a través de Internet.
- El router o firewall controla el acceso externo y separa los segmentos.
- La red LAN agrupa áreas internas y estaciones de trabajo.
- La red Wi-Fi institucional corresponde únicamente a dispositivos autorizados.
- La red de invitados permanece separada de los sistemas clínicos.
- El servidor de aplicaciones procesa el sistema de citas y gestión clínica.
- La base de datos central contiene información clínica, de usuarios y administrativa.
- El sistema de autenticación valida cuentas individuales y controla permisos.
- El registro de eventos recibe logs de acceso y operaciones relevantes.
- El área técnica concentra infraestructura crítica y controles físicos.
- Las copias de seguridad están protegidas y separadas del flujo operativo habitual.

## Uso previsto

Se proporcionan una fuente Mermaid, un archivo SVG y un archivo PNG exportable. El diagrama se puede usar en el informe y la presentación sin depender de que el lector admita bloques Mermaid.

No representa una captura ejecutada ni una topología validada con herramientas de simulación.