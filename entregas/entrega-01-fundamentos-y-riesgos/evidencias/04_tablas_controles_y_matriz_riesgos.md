# 04. Fundamentos, controles y matriz de riesgos

## 1. Fundamentos aplicados

| Concepto | Aplicación al caso | Ejemplo de control |
|---|---|---|
| Confidencialidad | La historia clínica y los resultados solo se consultan por funciones autorizadas. | Roles individuales, mínimo privilegio y revisión de accesos. |
| Integridad | Citas, resultados y registros deben mantenerse exactos y atribuibles. | Validación de cambios, bitácora protegida y auditoría. |
| Disponibilidad | El personal necesita servicios y datos en momentos de atención. | Copias protegidas, restauración probada y procedimiento de continuidad. |
| Autenticación | Se comprueba quién accede al sistema. | Cuenta individual y MFA para privilegios, como medida propuesta. |
| Autorización | El acceso se limita a tareas del rol. | Roles de admisión, personal clínico, laboratorio y administración. |
| Trazabilidad | Se identifica quién accedió o modificó información y cuándo. | Registro de eventos y revisión de actividad relevante. |
| No repudio | La evidencia permite atribuir operaciones críticas a una cuenta. | Cuentas individuales, registros íntegros y protección de auditoría. |
| Continuidad | Se prepara la operación ante fallos o pérdida de información. | Copias separadas, pruebas de recuperación y procedimientos manuales. |

## 2. Relación de controles con marcos

Las referencias de control son una guía para seleccionar medidas, no una declaración de certificación. Los códigos fueron contrastados con las fichas y referencias públicas de ISO, NIST y CIS incluidas en `05_registro_procedencia_datos.md`. La selección final depende del alcance y de una validación con responsables.

| Brecha / riesgo | Medida propuesta y justificación | ISO/IEC 27002:2022 | NIST CSF 2.0 | CIS Controls v8.1 (referencia; IG1 específico por confirmar) |
|---|---|---|---|---|
| Cuentas sin MFA o permisos excesivos (R-01, R-03) | Inventariar cuentas, activar MFA privilegiada y revisar permisos: reduce accesos indebidos con controles de bajo costo relativo. | 5.16 Gestión de identidades; 5.17 Información de autenticación; 5.18 Derechos de acceso | PR.AA-01; PR.AA-03; PR.AA-05 | Controles 5 y 6; salvaguarda 5.1 para inventario de cuentas |
| Recuperación insuficiente (R-02, R-09) | Proteger y separar respaldos; ensayar restauración: reduce el impacto de cifrado o borrado. | 8.13 Respaldo de información; 5.30 Preparación TIC para continuidad | PR.DS-11 | 11.2 Respaldos automatizados |
| Registros sin revisión (R-01, R-06) | Registrar accesos y cambios y revisar alertas: apoya detección, investigación y rendición de cuentas. | 8.15 Registro; 8.16 Actividades de monitoreo | DE.CM-01 | 8.2 Recolección de registros de auditoría |
| Equipos sin actualizar (R-08) | Aplicar actualizaciones de forma priorizada y controlada: reduce exposición a fallas corregidas. | 8.8 Gestión de vulnerabilidades técnicas | PR.PS-02 | Control 7, gestión de vulnerabilidades |
| Segmentación insuficiente (R-04, R-07) | Separar redes de usuarios, servicios y visitantes; restringir flujos necesarios. | 8.22 Segregación de redes | PR.IR-01 | Control 12, Gestión de infraestructura de red; aplicar salvaguardas IG1 pertinentes |
| Debilidad de aplicación web (R-05) | Definir requisitos de seguridad y prácticas de codificación; validar en laboratorio propio o autorizado. | 8.26 Requisitos de seguridad de aplicaciones; 8.28 Codificación segura | PR.PS-06 | Control 16, Seguridad de software de aplicación; no se atribuye aquí un nivel IG1 a una salvaguarda concreta |
| Acceso físico al área técnica (R-11) | Limitar y registrar acceso a equipos críticos. | 7.2 Entrada física | PR.AA-06 | Control 6, Gestión de control de acceso; complementar con controles físicos organizacionales |

**Justificación de controles prioritarios**

- **MFA y permisos por rol:** mitigan el riesgo de credenciales privilegiadas sin exigir reemplazar primero toda la plataforma. El esfuerzo inicial es gestionar cuentas, factores y procedimientos de recuperación.
- **Respaldos aislados y restauración probada:** reducen el impacto de ransomware o borrado. Guardar copias no basta si una cuenta comprometida también puede eliminarlas o si nunca se prueba su recuperación.
- **Parches y protección de endpoints:** disminuyen una vía común de propagación; se priorizan sistemas expuestos y equipos de funciones críticas.
- **Segmentación y registros:** limitan el movimiento entre zonas y mejoran la detección; requieren cambios de red y una revisión operativa continua.
- **Seguridad de aplicaciones:** la revisión se plantea solo en un entorno propio o expresamente autorizado. No se ejecutan pruebas en esta entrega.

### Nota sobre CIS e IG1

Se usan CIS Controls v8.1 y, cuando se dispone de una referencia cotejada en el workbook de NIST CSF 2.0, se citan los safeguards 5.1, 8.2 y 11.2. Esa referencia no basta para afirmar que cada safeguard pertenece a IG1. Por ello, MFA, parches, red y aplicaciones se relacionan a nivel de Control; su asignación a IG1 queda pendiente de cotejo con el catálogo oficial completo. La organización ficticia no declara adoptar CIS ni cumplirlo.

### 2.1 Diez medidas de seguridad física y lógica

Las siguientes medidas son propuestas para una organización pequeña; la selección y el orden deben validarse con responsables y recursos disponibles.

| # | Medida | Tipo | Aplicación y justificación |
|:-:|---|---|---|
| 1 | Activar MFA para cuentas privilegiadas | Lógica | Reduce el riesgo de toma de cuentas por robo de contraseña (R-03). |
| 2 | Mantener cuentas individuales y mínimo privilegio; revisar permisos periódicamente | Lógica/organizativa | Limita acceso a historias y resultados según función (R-01, R-06). |
| 3 | Separar respaldos, restringir su borrado y probar restauraciones | Lógica/operativa | Aumenta la posibilidad de recuperar datos tras cifrado o pérdida (R-02, R-09). |
| 4 | Mantener inventario, parches priorizados y protección de endpoints | Lógica | Reduce exposición a vulnerabilidades y propagación de malware (R-04, R-08). |
| 5 | Separar redes clínicas, administrativas y de invitados; filtrar flujos necesarios | Lógica | Limita el movimiento lateral desde equipos o visitantes (R-04, R-07). |
| 6 | Centralizar registros relevantes y revisar alertas de accesos y cambios | Lógica/operativa | Facilita detectar actividad inusual e investigar eventos (R-01, R-06). |
| 7 | Aplicar requisitos de seguridad y revisión autorizada a la aplicación web | Lógica | Reduce errores de validación y exposición de datos (R-05). |
| 8 | Cifrar y bloquear dispositivos móviles; establecer reporte de pérdida y borrado remoto | Lógica | Reduce exposición de sesiones o datos temporales tras pérdida (R-12). |
| 9 | Restringir el acceso físico al área técnica y registrar visitas | Física | Dificulta manipulación o acceso no autorizado a servidores (R-11). |
| 10 | Proteger equipos críticos con energía de respaldo y medidas ambientales básicas | Física | Reduce interrupciones por cortes eléctricos o condiciones del área técnica (R-10). |

## 3. Método de valoración

La probabilidad (P) y el impacto (I) se estiman de 1 a 5. `Nivel numérico = P × I`.

| Valor | Probabilidad | Impacto |
|---:|---|---|
| 1 | Muy rara en el escenario | Insignificante; sin interrupción material |
| 2 | Improbable, aunque posible | Menor; recuperación sencilla |
| 3 | Posible dadas las debilidades asumidas | Moderado; afecta un proceso o requiere trabajo adicional |
| 4 | Probable si no se aplica tratamiento | Severo; puede interrumpir varios procesos o exponer datos sensibles |
| 5 | Muy probable o casi cierta en el escenario | Crítico; afectación grave de privacidad, atención o continuidad |

| Puntaje P × I | Clasificación |
|---:|---|
| 16–25 | 🔴 Crítico |
| 10–15 | 🟠 Alto |
| 5–9 | 🟡 Moderado |
| 1–4 | 🟢 Bajo |

Los niveles y sus justificaciones son **⚪ juicios analíticos** para comparación inicial, no datos estadísticos. En la matriz, 🟣 identifica el escenario/debilidad generados y ⚪ las estimaciones P/I.

### 3.1 Amenazas y perfiles considerados

Los escenarios no atribuyen conducta a personas reales. Se consideran amenazas internas y externas pertinentes al caso:

| Amenaza | Aplicación al escenario | Riesgos relacionados |
|---|---|---|
| Ransomware, malware y propagación | Equipo comprometido puede cifrar datos o alcanzar otros segmentos. | R-02, R-04, R-08, R-09 |
| Phishing, ingeniería social y robo de credenciales | Un mensaje engañoso puede facilitar la toma de una cuenta. | R-03 |
| Acceso no autorizado y abuso de privilegios | Permisos amplios o cuentas comprometidas exponen información clínica. | R-01, R-03 |
| Error humano, modificación o borrado | Una acción accidental puede alterar resultados o afectar copias. | R-02, R-06, R-09 |
| Mala configuración y ataque a aplicación/BD | Una debilidad hipotética puede exponer formularios, API o datos. | R-05 |
| Interceptación Wi-Fi o acceso lateral desde invitados | La separación de redes debe validarse en el modelo. | R-07 |
| Pérdida de equipo, acceso físico o interrupción de servicio | Puede afectar dispositivos, servidores o continuidad. | R-10, R-11, R-12 |

| Perfil hipotético | Ejemplo de exposición considerada |
|---|---|
| Interno negligente | Abre un adjunto engañoso o comparte acceso por conveniencia. |
| Interno malintencionado | Usa permisos legítimos para consultar o alterar datos sin autorización. |
| Atacante externo | Busca credenciales o servicios expuestos para acceder al entorno. |
| Ciberdelincuente | Intenta extorsión mediante robo o cifrado de información. |
| Bot automatizado | Prueba de forma masiva servicios web visibles desde Internet. |
| Competidor desleal | Perfil teórico de amenaza a la confidencialidad, sin atribución a una entidad. |
| Oportunista | Aprovecha un dispositivo extraviado, una red abierta o una puerta sin control. |

## 4. Matriz de riesgos 5 × 5

| ID | Activo | Amenaza | Vulnerabilidad del escenario | P | I | NR | Nivel | Tratamiento (tipo + medida) | Plazo sugerido | Origen y justificación P/I |
|:-:|---|---|---|:-:|:-:|:-:|---|---|---|---|
| R-01 | ACT-01 Historia clínica | Acceso no autorizado | Permisos por rol no revisados | 3 | 5 | 15 | 🟠 Alto | Mitigar: mínimo privilegio, recertificación de accesos y auditoría | 0–30 días | 🟣 debilidad; ⚪ P3 porque el escenario permite permisos amplios; I5 por sensibilidad clínica. |
| R-02 | ACT-15 Copias / ACT-08 BD | Ransomware o pérdida de datos | Copias sin aislamiento ni restauración probada | 4 | 5 | 20 | 🔴 Crítico | Mitigar: copias separadas, acceso restringido y simulacro de restauración | 0–30 días | 🟣 debilidad; ⚪ P4 por exposición asumida a malware; I5 por impacto sobre continuidad y datos. |
| R-03 | ACT-17 Credenciales privilegiadas | Phishing y toma de cuenta | MFA privilegiada no asumida | 4 | 5 | 20 | 🔴 Crítico | Mitigar: MFA, cuentas administrativas separadas y alertas | 0–30 días | 🟣 debilidad; ⚪ P4 por plausibilidad del engaño; I5 por privilegios y alcance potencial. |
| R-04 | ACT-11 Red LAN | Propagación de malware | Segmentación y reglas entre zonas no asumidas | 4 | 4 | 16 | 🔴 Crítico | Mitigar: segmentar, filtrar flujos y mantener protección de endpoints | 1–3 meses | 🟣 debilidad; ⚪ P4 si un equipo es comprometido; I4 por posible afectación de varias áreas. |
| R-05 | ACT-06 Aplicación web | Abuso de formularios o API | Validación y revisión de seguridad insuficientes en el modelo | 3 | 5 | 15 | 🟠 Alto | Mitigar: requisitos seguros, validación y revisión en entorno autorizado | 1–3 meses | 🟣 debilidad hipotética; ⚪ P3 por exposición de la aplicación; I5 por acceso a datos/servicios. |
| R-06 | ACT-04 Resultados de laboratorio | Alteración o borrado | Registro de cambios y revisión de permisos limitados | 2 | 5 | 10 | 🟠 Alto | Mitigar: control por rol, bitácora protegida y revisión de cambios | 1–3 meses | 🟣 debilidad; ⚪ P2 por evento menos frecuente; I5 por posible efecto sobre atención. |
| R-07 | ACT-13 Wi-Fi de invitados | Acceso lateral a recursos internos | Aislamiento de invitados no validado | 3 | 4 | 12 | 🟠 Alto | Mitigar: separar SSID/VLAN y permitir solo el acceso requerido | 1–3 meses | 🟣 brecha; ⚪ P3 por conectividad de visitantes; I4 por posible exposición de la red. |
| R-08 | ACT-09 Estaciones de trabajo | Malware en equipo sin actualizar | Parches y protección de endpoints insuficientes | 4 | 4 | 16 | 🔴 Crítico | Mitigar: inventario, parches priorizados y protección de endpoints | 1–3 meses | 🟣 debilidad; ⚪ P4 por exposición repetida; I4 por propagación/interrupción potencial. |
| R-09 | ACT-15 Copias de seguridad | Borrado o cifrado de copias | Administración de copias accesible desde cuentas operativas | 3 | 5 | 15 | 🟠 Alto | Mitigar: separar credenciales, restringir borrado y mantener copia protegida | 0–30 días | 🟣 debilidad; ⚪ P3 por privilegios compartidos; I5 si se pierde capacidad de recuperación. |
| R-10 | ACT-06 Servicios clínicos | Corte de Internet o energía | Dependencias y procedimiento alterno no documentados | 3 | 4 | 12 | 🟠 Alto | Mitigar: documentar continuidad, contactos y procedimiento manual | 3–6 meses | 🟣 supuesto; ⚪ P3 por dependencia externa; I4 por retraso de varios procesos. |
| R-11 | ACT-07 Servidor de aplicaciones | Acceso físico no autorizado | Control de ingreso al área técnica no definido en el escenario | 2 | 5 | 10 | 🟠 Alto | Mitigar: restringir llaves/credenciales y registrar visitas | 1–3 meses | 🟣 brecha asumida; ⚪ P2 por menor frecuencia; I5 por acceso a infraestructura crítica. |
| R-12 | ACT-10 Dispositivos móviles | Pérdida o robo | Bloqueo y cifrado no confirmados en el modelo | 3 | 4 | 12 | 🟠 Alto | Mitigar: bloqueo, cifrado, borrado remoto y reporte de pérdida | 1–3 meses | 🟣 brecha asumida; ⚪ P3 por movilidad; I4 por sesiones o datos temporales expuestos. |

### Mapa de calor

Las celdas muestran IDs; los niveles se calculan con `P × I`.

| P \ I | 1 | 2 | 3 | 4 | 5 |
|---:|---|---|---|---|---|
| 5 | — | — | — | — | — |
| 4 | — | — | — | R-04, R-08 · 16 🔴 | R-02, R-03 · 20 🔴 |
| 3 | — | — | — | R-07, R-10, R-12 · 12 🟠 | R-01, R-05, R-09 · 15 🟠 |
| 2 | — | — | — | — | R-06, R-11 · 10 🟠 |
| 1 | — | — | — | — | — |

## 5. Priorización y hoja de ruta

1. **0–30 días:** R-02, R-03, R-01 y R-09. Primero reducir la posibilidad de perder credenciales privilegiadas y asegurar recuperación de datos sensibles. Las medidas tienen alcance directo sobre riesgos 🔴 y 🟠 con impacto 5.
2. **1–3 meses:** R-04, R-05, R-06, R-07, R-08, R-11 y R-12. Requieren trabajo coordinado en red, aplicación, endpoints, accesos físicos y dispositivos.
3. **3–6 meses:** R-10. Documentar continuidad y alternativas operativas, validando dependencias y responsabilidades.

La prioridad no depende solo del puntaje: también considera sensibilidad clínica, alcance de la interrupción, facilidad de tratamiento y esfuerzo de implantación. Las fechas son horizontes sugeridos para un ejercicio; una entidad real debería aprobarlas y asignar responsables.
