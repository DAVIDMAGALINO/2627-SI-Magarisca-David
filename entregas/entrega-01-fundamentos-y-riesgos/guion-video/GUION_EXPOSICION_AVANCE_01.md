# Guion cronometrado — Entrega 01

**Duración objetivo:** 6 minutos · **Diapositivas:** 10  
**Antes de grabar:** reemplaza los campos de la portada, practica con cronómetro y explica con tus propias palabras. La clínica y sus datos son ficticios.

## Grabación vinculada

[Ver la grabación de la Entrega 01 en Microsoft Stream](<https://ueaeduec-my.sharepoint.com/:v:/r/personal/df_magariscal_uea_edu_ec/_layouts/15/stream.aspx?id=%2Fpersonal%2Fdf_magariscal_uea_edu_ec%2FDocuments%2FGrabaciones%2FReuni%C3%B3n%20con%20MAGARISCA%20LINO%20DAVID%20FERNANDO-20261223_104036-Grabaci%C3%B3n%20de%20la%20reuni%C3%B3n.mp4&share=cQpHuxIig2e-TqowrV1b5qdIEgUDiQk-8J1njVHLjGVPUk5oBw&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D>).

## Diapositiva 1 · 0:00–0:25

Buenos días. Presento el avance de la Entrega 01 de Seguridad Informática, correspondiente a fundamentos, entorno organizacional y gestión de riesgos. El caso utilizado es la Clínica Integral Amazónica del Sur, una organización ficticia creada para este ejercicio. El objetivo es mostrar cómo se identifican sus activos, qué riesgos podrían afectar la atención y qué medidas se recomiendan. No se realizaron pruebas sobre sistemas.

## Diapositiva 2 · 0:25–1:00

El escenario representa una clínica ambulatoria con laboratorio y farmacia. Se supone que cuenta con alrededor de cuarenta usuarios, un equipo TIC de tres personas y siete áreas funcionales. Esos datos, junto con los sistemas y la arquitectura, son generados; no describen una institución real. Las valoraciones de criticidad y riesgo son juicios analíticos, mientras que los estándares son fuentes públicas. Esta distinción es importante: el documento no presenta supuestos como si fueran hallazgos observados.

## Diapositiva 3 · 1:00–1:35

La atención sigue una cadena: solicitud de cita, admisión, atención clínica, resultados y seguimiento. En cada etapa se necesita información privada, exacta y disponible para las personas autorizadas. Si se expone una historia clínica, se afecta la confidencialidad; si se modifica un resultado sin control, se compromete su integridad; y si el sistema se interrumpe, se retrasan varios procesos. Por eso analizamos dependencias compartidas, no solo equipos de forma aislada.

## Diapositiva 4 · 1:35–2:10

El inventario contiene dieciocho activos en nueve categorías. La clasificación usa confidencialidad, integridad y disponibilidad, con valores de uno a tres. Por ejemplo, la historia clínica recibe tres en las tres dimensiones porque es sensible, debe conservar exactitud y necesita estar disponible para el personal autorizado. La base de datos, las credenciales privilegiadas, los resultados y las copias también son críticos. Estos puntajes iniciales deberían validarse con responsables en un entorno real.

## Diapositiva 5 · 2:10–2:45

Este es un modelo conceptual, no la red real de una organización. Muestra áreas de usuarios, Internet, un firewall, aplicación, servidor y base de datos, además de las redes institucional y de invitados. Para construir riesgos se supone filtrado perimetral básico y acceso con contraseña. No se da por hecho que exista MFA privilegiada, segmentación comprobada, respaldo aislado con restauración probada ni revisión central de eventos. Esas son brechas hipotéticas, no conclusiones de una auditoría.

## Diapositiva 6 · 2:45–3:25

Los controles se relacionan con marcos conocidos. ISO 27001 guía la gestión de riesgos y el sistema de gestión; ISO 27002 ofrece controles de referencia. NIST CSF 2.0 organiza resultados en Govern, Identify, Protect, Detect, Respond y Recover. Para este caso proponemos mínimo privilegio y MFA, respaldos separados, registro de actividades y actualización priorizada. CIS v8.1 sirve como referencia complementaria. No afirmamos certificación ni cumplimiento, y no presentamos el nivel IG1 como verificado para cada salvaguarda.

## Diapositiva 7 · 3:25–4:05

La matriz contiene doce escenarios. Estimamos probabilidad e impacto en una escala cualitativa de uno a cinco y calculamos el nivel multiplicándolos. Hay cuatro riesgos críticos y ocho altos; esta distribución refleja los escenarios elegidos, no estadísticas de incidentes. R-02 y R-03 obtienen veinte sobre veinticinco. R-04 y R-08 obtienen dieciséis. Las estimaciones se justifican en la matriz y deben revisarse si cambian los supuestos.

## Diapositiva 8 · 4:05–4:55

Explico R-02: ransomware o pérdida de datos cuando las copias no están aisladas ni se ha probado su restauración. Se estima probabilidad cuatro e impacto cinco, para un nivel veinte, crítico. Si una copia está conectada a las mismas cuentas o equipos, un incidente podría afectar datos y también la recuperación. El tratamiento es mitigar: mantener copias separadas, restringir quién puede borrarlas y practicar restauraciones. La prueba permite comprobar que la recuperación funciona y cuánto tarda. R-03 obtiene la misma puntuación y también requiere prioridad; aquí uso R-02 para explicar una acción verificable.

## Diapositiva 9 · 4:55–5:35

La hoja de ruta ubica respaldos, MFA y revisión de permisos en los primeros treinta días. En uno a tres meses plantea segmentación, parches, mejora de aplicaciones y registros, así como controles para equipos móviles y acceso físico. En tres a seis meses propone documentar continuidad y alternativas operativas. Es una secuencia académica que considera impacto y esfuerzo; no es un plan aprobado por una organización. En una aplicación real harían falta responsables, presupuesto y validación técnica.

## Diapositiva 10 · 5:35–6:00

En conclusión, la seguridad depende de proteger los datos clínicos y las identidades, y de poder recuperar la operación. El trabajo es documental: no se hicieron escaneos, no se reportan incidentes y no se afirma que los controles estén implementados. El inventario, la matriz, el informe y el registro de procedencia quedan disponibles en el repositorio. Gracias.

---

**Control antes de entregar:** confirma que dura entre 5 y 7 minutos, que la matriz se lee en pantalla, que el video explica el caso, un riesgo prioritario y su tratamiento, y que el enlace permite el acceso al docente. El enlace está registrado en el [README de la entrega](../README.md#video-de-exposición).
