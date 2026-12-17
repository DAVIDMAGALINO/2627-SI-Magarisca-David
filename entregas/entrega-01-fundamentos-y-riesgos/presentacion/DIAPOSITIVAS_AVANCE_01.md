---
marp: true
theme: default
paginate: true
size: 16:9
header: "SEGURIDAD INFORMÁTICA | ENTREGA 01"
footer: "Caso académico ficticio · Universidad Estatal Amazónica · 2026"
style: |
  section {
    background: #f5f8fc;
    color: #172b4d;
    font-family: Aptos, Arial, sans-serif;
    font-size: 25px;
    padding: 48px 64px;
  }
  h1 { color: #10345b; font-size: 1.65em; }
  h2 { color: #137c8b; font-size: 1.08em; }
  strong { color: #10345b; }
  table { width: 100%; font-size: 0.72em; }
  th { background: #10345b; color: #fff; }
  td, th { padding: 7px 10px; }
  blockquote { border-left: 6px solid #e6a23c; color: #344563; }
  section.lead { background: #10345b; color: #fff; }
  section.lead h1, section.lead h2 { color: #fff; }
  section.lead header, section.lead footer { color: #d5e5f5; }
  section.risk-matrix table { font-size: 0.61em; }
  section.risk-matrix table { width: 100%; table-layout: fixed; }
---
<!-- _class: lead -->

# Seguridad informática
## Fundamentos, entorno organizacional y gestión de riesgos

**Entrega 01 · Secciones 1, 2 y 3**

Clínica Integral Amazónica del Sur<br>
<small><strong>Integrantes:</strong> Chango Alarcón David Hipólito · Castro Moreira Katherine Valeria · Magarisca Lino David Fernando<br>
<strong>Fecha:</strong> 20 de diciembre de 2026</small>

---

# 1. El caso y el alcance

### Una clínica ficticia para analizar decisiones reales

| Escenario | Alcance del ejercicio |
|---|---|
| Atención ambulatoria, laboratorio y farmacia | 40 usuarios y 3 personas TIC, como supuestos |
| Siete áreas funcionales | Admisión, medicina, enfermería, laboratorio, farmacia, administración y TIC |
| Servicios digitales de citas y gestión clínica | Análisis documental; no se probaron sistemas |

**Procedencia:** estructura, tamaño, sistemas y brechas son **generados (🟣)**; las valoraciones son **juicios del analista (⚪)**; los estándares son **fuentes públicas (🟢)**. No se atribuyen datos internos a una clínica real.

---

# 2. La atención depende de la información

### Flujo que debe mantenerse privado, exacto y disponible

**Solicitud de cita** → **Admisión** → **Atención clínica** → **Resultado de laboratorio** → **Seguimiento**

- Una exposición puede afectar la privacidad de la información clínica.
- Una modificación sin trazabilidad puede reducir la confiabilidad de un resultado.
- Una interrupción puede retrasar citas y procesos de atención.

**Hallazgo de diseño:** la base de datos, las identidades y los respaldos son dependencias compartidas por varias áreas; su protección tiene un efecto transversal.

---

# 3. Activos prioritarios y clasificación CID

Escala analítica de 1 a 3 por dimensión; **total = C + I + D**. Los puntajes son iniciales y requieren validación de responsables.

| Activo ilustrativo | C | I | D | Total | Criticidad |
|---|:-:|:-:|:-:|:-:|---|
| Historia clínica | 3 | 3 | 3 | 9 | Crítico |
| Resultados de laboratorio | 3 | 3 | 3 | 9 | Crítico |
| Cuentas privilegiadas | 3 | 3 | 3 | 9 | Crítico |
| Base de datos central | 3 | 3 | 3 | 9 | Crítico |
| Copias de seguridad | 3 | 3 | 3 | 9 | Crítico |

**Inventario completo:** 18 activos en nueve categorías, con ID, propietario, justificación y origen en `evidencias/02_inventario_y_clasificacion_activos_cid.md`.

---

# 4. Entorno inicial: modelo conceptual

| Zona de usuarios | Servicios y protección | Información y recuperación |
|---|---|---|
| Áreas clínicas y administrativas | Internet → firewall/router | Aplicación web |
| LAN y Wi-Fi institucional | Cuentas individuales | Servidor de aplicaciones |
| Wi-Fi de invitados | Controles propuestos: MFA, segmentación, registros | Base de datos y copias |

**Supuestos por validar:** se modelan filtrado perimetral básico y autenticación con contraseña. No se asumen MFA privilegiada, segmentación validada, respaldos aislados probados ni monitoreo central revisado.

> Modelo académico generado; no representa la red real de una organización.

---

# 5. Fundamentos y marcos aplicados

| Necesidad | Medida propuesta | Referencia orientativa |
|---|---|---|
| Limitar acceso | Cuentas individuales, mínimo privilegio y MFA privilegiada | ISO/IEC 27002:2022, 5.16–5.18 · NIST PR.AA |
| Recuperar operación | Copias protegidas y pruebas de restauración | ISO 27002, 8.13 · NIST PR.DS-11 · CIS 11.2 |
| Detectar cambios | Registros protegidos y revisión de eventos | ISO 27002, 8.15–8.16 · NIST DE.CM-01 · CIS 8.2 |
| Reducir exposición | Gestión de vulnerabilidades y actualizaciones | ISO 27002, 8.8 · NIST PR.PS-02 |

ISO/IEC 27001 orienta la gestión de riesgos; ISO/IEC 27002, la selección de controles; NIST CSF 2.0, las funciones Govern, Identify, Protect, Detect, Respond y Recover. CIS v8.1 se usa como referencia de salvaguardas; **no se declara conformidad ni nivel IG1 verificado**.

---
<!-- _class: risk-matrix -->

# 6. Matriz de riesgos 5 × 5

**Nivel = probabilidad × impacto.** Crítico: 16–25 · Alto: 10–15 · Moderado: 5–9 · Bajo: 1–4.

| P \ I | 1 | 2 | 3 | 4 | 5 |
|---:|:---:|:---:|:---:|:---:|:---:|
| 5 | — | — | — | — | — |
| 4 | — | — | — | R-04, R-08<br>16 · Crítico | R-02, R-03<br>20 · Crítico |
| 3 | — | — | — | R-07, R-10, R-12<br>12 · Alto | R-01, R-05, R-09<br>15 · Alto |
| 2 | — | — | — | — | R-06, R-11<br>10 · Alto |
| 1 | — | — | — | — | — |

**Resultado inicial:** 12 escenarios; 4 críticos y 8 altos. P e I son estimaciones cualitativas, no estadísticas ni hallazgos de incidentes.

---

# 7. Riesgo prioritario: recuperación ante ransomware

### R-02 · Respaldos sin aislamiento ni restauración probada

| Probabilidad | Impacto | Nivel | Tratamiento |
|:-:|:-:|:-:|---|
| 4 / 5 | 5 / 5 | **20 · Crítico** | **Mitigar** |

- **Consecuencia posible:** cifrado o pérdida de datos y retraso de varios procesos.
- **Medida:** mantener copias separadas, restringir quién puede borrarlas y ensayar restauraciones.
- **Por qué primero:** reduce el impacto de una interrupción severa y permite comprobar la recuperación, no solo la existencia de copias.

Empata en puntuación con R-03 (cuenta privilegiada); la selección aquí es para explicar una medida concreta, no para minimizar el otro riesgo.

---

# 8. Hoja de ruta sugerida

| Horizonte | Acciones prioritarias |
|---|---|
| **0–30 días** | Separar y proteger respaldos (R-02, R-09); MFA y revisión de permisos (R-03, R-01). |
| **1–3 meses** | Segmentar redes, priorizar parches, reforzar aplicación y registros; controles de acceso físico y móvil. |
| **3–6 meses** | Documentar continuidad y alternativas operativas (R-10), con responsables y ejercicios de revisión. |

La secuencia considera nivel e impacto, sensibilidad clínica, esfuerzo y facilidad de mitigación. Es una propuesta académica, no un compromiso operativo.

---

# 9. Conclusiones y límites

- La clasificación CID hace visibles las dependencias críticas: datos clínicos, credenciales, base de datos y recuperación.
- La primera recomendación es proteger identidades y respaldos; después reducir propagación y exposición.
- Los códigos ISO/NIST/CIS orientan controles, pero **no prueban certificación, cumplimiento ni implantación**.
- La clínica, su arquitectura, sus debilidades y sus riesgos son ficticios; no se realizaron escaneos ni pruebas.

**Evidencias:** inventario y matriz completos, registro de procedencia, informe y diagrama editable en el repositorio de la Entrega 01.

**Referencias principales:** NIST CSF 2.0 (NIST, 2024); ISO/IEC 27001:2022 y 27002:2022 (ISO, 2022); CIS Controls v8.1 (CIS).
