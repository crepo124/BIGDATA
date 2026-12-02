# Proyecto final — Tópicos de Big Data

## Contexto

- **Tema:** Cruces peatonales y siniestros.
- **Problema:** ¿Dónde se concentraron los siniestros con peatones y las quejas sobre señalización vial en 2025?
- **Integrantes:** Víctor Sebastien Dávalos León y Jonathan Abraham Bonifacio Moreno.
- **Periodo de análisis:** del 1 de enero al 31 de diciembre de 2025.

## Fuentes de datos

1. [Motor Vehicle Collisions – Crashes](https://data.cityofnewyork.us/d/h9gi-nx95).
2. [NYC 311 Service Requests](https://data.cityofnewyork.us/d/erm2-nwe9), filtrada para quejas de `traffic signal` del periodo de análisis.

Documentar en el notebook los enlaces, formato, campos utilizados y filtros aplicados. Las fuentes históricas, si se usan, serán únicamente de referencia.

## Visualizaciones requeridas

1. Siniestros mensuales.
2. Peatones afectados por distrito.
3. Quejas de señalización.
4. Comparación distrital.

## Requisitos de entrega

- Ejecutar ingesta, exploración, limpieza, transformación, integración y análisis en **Databricks** con **PySpark** y **Spark SQL**.
- Usar Unity Catalog, esquemas, volúmenes y tablas Delta conforme a la rúbrica.
- Documentar el notebook con celdas Markdown, títulos, explicaciones, comentarios y resultados de ejecución.
- Identificar dimensiones, tipos de datos, nulos, duplicados, inconsistencias y valores atípicos antes de definir las reglas de limpieza.
- Generar tablas analíticas y exportar únicamente datos agregados para Tableau.
- Construir en Tableau un dashboard interactivo con las cuatro visualizaciones, título, integrantes, fuentes, etiquetas, leyendas y filtros o acciones.
- Mantener consistencia entre notebook, dashboard y presentación; sustentar conclusiones en los resultados.

## Arquitectura y metodología

Aplicar el flujo de clase **stage → clean → datamart** en Databricks:

- **stage:** archivos o datos de origen, conservados sin transformación analítica.
- **clean:** datos validados, depurados, transformados e integrados.
- **datamart:** tablas Delta agregadas para indicadores y exportación a Tableau.

Los nombres de catálogo, esquemas, volúmenes y tablas deberán ser propios del equipo para no sobrescribir objetos ajenos.

## Fases

1. Preparación: documentar problema, objetivos, fuentes, arquitectura y estructura del proyecto.
2. Ingesta: comprobar acceso y cargar fuentes en Databricks.
3. Exploración: perfilar esquemas, calidad, cobertura temporal y claves de integración.
4. Limpieza e integración: definir y aplicar reglas; integrar los datos necesarios para el análisis.
5. Análisis y exportación: crear indicadores y tablas del datamart; exportar resultados agregados.
6. Validación: comprobar periodos, conteos, nulos, duplicados, uniones y resultados de las tablas analíticas.
7. Tableau: crear las cuatro visualizaciones y el dashboard interactivo.
8. Presentación: explicar problema, fuentes, arquitectura, metodología, hallazgos, conclusiones y limitaciones.

## Restricciones

- Limitar todo cambio del proyecto a `Proyecto_3er_Parcial`.
- No versionar credenciales, tokens, secretos, archivos `.env`, configuraciones locales ni datasets descargados.
- Conservar `docs/asignacion.xlsx` y `docs/rubrica.pdf` únicamente como referencias locales, sin versionarlos.
- No descargar fuentes a la computadora local; la ingesta y el almacenamiento operativo se realizarán en Databricks.
- No eliminar valores atípicos automáticamente: documentar su diagnóstico y justificar todo filtro.
- Evitar afirmaciones causales cuando el análisis sea descriptivo o comparativo.
