# Guia Paso a Paso: Configuracion Base del Proyecto de Seguridad Informatica (UEA)

Este documento describe la base para desarrollar la Guia de Practicas #01 de la asignatura Seguridad Informatica (`UEA-L-UFPTI-015`) con una metodologia incremental y memoria persistente Graphify.

> Importante: en esta fase inicial no se resuelven las actividades tecnicas. Primero se prepara la estructura profesional y se deja pendiente la seleccion de la organizacion del caso de estudio.

## Requisitos previos

- Cuenta de GitHub y Git instalado.
- VS Code, Antigravity o un entorno compatible.
- PDF oficial de la guia descargado desde Moodle UEA.
- Python 3.11+ y, preferiblemente, `uv`.

## Paso 1: Crear y clonar el repositorio

Crear el repositorio con el formato `2627-SI-Apellido-Nombre`, incluido un README inicial, y clonarlo localmente.

```bash
git clone https://github.com/<tu-usuario>/2627-SI-Apellido-Nombre.git
cd 2627-SI-Apellido-Nombre
```

## Paso 2: Analizar la guia sin ejecutar el trabajo tecnico

Guardar el PDF oficial en `guia/` y registrar en el README:

- ficha de la asignatura;
- objetivo y alcance;
- nueve secciones de la practica;
- restricciones eticas y legales;
- herramientas recomendadas;
- hoja de ruta incremental;
- estado pendiente de seleccion de la organizacion.

No realizar escaneos, pruebas ni intervenciones sobre sistemas reales sin autorizacion.

## Paso 3: Crear cuatro entregas parciales e incrementales

El proyecto se divide en:

1. Fundamentos y riesgos: secciones 1, 2 y 3.
2. Seguridad web: acumulado y seccion 4.
3. Seguridad en bases de datos: acumulado y seccion 5.
4. Redes y propuesta final: acumulado y secciones 6, 7, 8 y 9.

Cada entrega debe contener `documento/`, `presentacion/`, `guion-video/` y `evidencias/`.

## Paso 4: Guardar el avance inicial

```bash
git add README.md guia entregas
git commit -m "docs: agregar guia de practicas y estructura incremental de 4 entregas"
git push origin main
```

## Paso 5: Instalar memoria persistente Graphify

Instalar Graphify:

```bash
uv tool install graphifyy
graphify --help
```

Sin `uv`, puede utilizarse `pip install graphifyy`.

Inicializar la memoria con:

```bash
graphify antigravity install
graphify hook install
```

Construir el grafo inicial en `graphify-out/`, incluyendo `graph.json`, `GRAPH_REPORT.md`, `graph.html` y `wiki/index.md`. El `.gitignore` debe excluir `graphify-out/cache/`, sidecars temporales y archivos locales del sistema.

## Restricciones y alcance

Todo trabajo posterior debe mantenerse dentro de entornos propios, simulados o expresamente autorizados. Esta fase no incluye ejecucion de vulnerabilidades, escaneos reales ni pruebas sobre sistemas ajenos.

## Siguiente paso

Elegir una organizacion real o ficticia e iniciar la Entrega 01 con las secciones 1, 2 y 3. Para continuar con el desarrollo paso a paso, consulta la [Guia 2: preparar y entregar la Entrega 01](./GUIA_PASO_A_PASO_ENTREGA_01.md).

## Continuacion: Guia 2

La Guia 2 detalla la convencion para etiquetar datos, los archivos de evidencias, el informe, las diapositivas, el video, el README de la entrega y la revision final contra la rubrica del EVA.