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

## Decisiones técnicas — Fase 2 (implementación)

- El único notebook principal es `notebooks/Proyecto_Final_BigData.ipynb`; las fases posteriores se agregarán ahí.
- Las fuentes se consultan desde Databricks mediante los endpoints SODA oficiales JSON: `h9gi-nx95` (NYPD Crashes) y `erm2-nwe9` (NYC 311).
- El alcance de ingesta usa el intervalo `[2025-01-01T00:00:00, 2026-01-01T00:00:00)`. Stage conserva todos los crashes de 2025 y las solicitudes 311 de 2025 con `complaint_type = 'Traffic Signal Condition'`.
- Stage conserva todas las columnas declaradas por los metadatos oficiales y agrega únicamente metadatos técnicos de extracción. Los JSON de respuesta se almacenan en un volumen administrado de Unity Catalog por `ingestion_run_id`.
- Las fuentes SODA son públicas y la ejecución ocurre dentro de Databricks; no se usan `.env`, `.env.example`, tokens ni credenciales en el notebook.
- Los identificadores oficiales `collision_id` y `unique_key` son texto; la paginación usa orden ascendente y cursor textual, con timeout y reintentos limitados para errores transitorios.
- Tras descargar, se leen exclusivamente los JSON del `ingestion_run_id` actual. Antes de publicar se validan conteos dinámicos de API, claves no nulas y únicas, cobertura temporal y la categoría fuente de 311.
- Solo después de validar se reemplaza por `overwrite` la tabla Delta completa de cada fuente. Si falla una validación, la tabla Delta anterior y todos los JSON históricos se conservan.
- El criterio de peatones (`number_of_pedestrians_injured > 0 OR number_of_pedestrians_killed > 0`) identifica siniestros con peatones lesionados o fallecidos. Se documenta en fase 2, pero no se aplica hasta `clean`.

## Fase 2 — completada y validada en Databricks Free Edition

- Conectividad SODA y Unity Catalog verificadas correctamente.
- `stage.crashes_2025_raw`: 85,559 registros en 9 páginas JSON; conteos de API, descarga, validación y Delta coincidentes.
- `stage.service_requests_traffic_signal_2025_raw`: 47,998 registros en 5 páginas JSON; conteos de API, descarga, validación y Delta coincidentes.
- Total validado: 133,557 registros y 14 páginas JSON.

## Fase 3 — completada y validada en Databricks Free Edition

- `stage.crashes_2025_raw`: 85,559 filas y 33 columnas; `stage.service_requests_traffic_signal_2025_raw`: 47,998 filas y 52 columnas.
- Ambas fuentes tienen cero claves nulas, duplicados, fechas inválidas o registros fuera de 2025.
- Se identificaron 8,888 siniestros con peatones y 9,253 peatones afectados.
- Crashes: 7,100 `borough` nulos, 16,916 ZIP nulos, 726 coordenadas nulas y 1,915 coordenadas `(0,0)`. 311: 267 `borough = Unspecified`, 3,083 ZIP nulos y 3,081 coordenadas nulas.
- Las ocho métricas de personas, peatones, ciclistas y conductores revisadas no tienen nulos ni negativos. La integración se conserva como comparación agregada por distrito, sin uniones fila a fila.

## Fases 4–6 — implementadas, pendientes de ejecución real

- El notebook contiene secciones autónomas para limpieza, transformación e integración agregada; crean tablas Delta en `clean` tras validaciones críticas previas a `overwrite`.
- Normalizan distrito a los cinco valores permitidos o `UNKNOWN`, normalizan descriptores 311 vacíos a `UNKNOWN`, invalidan coordenadas incorrectas sin eliminar filas y conservan extremos válidos.
- El datamart crea cuatro tablas para Tableau: siniestros peatonales mensuales, peatones afectados por distrito, quejas por distrito y descriptor, y comparación de los cinco distritos. Exporta exactamente cuatro salidas CSV agregadas en un volumen Unity Catalog.
- La fase 6 concilia `stage`, `clean`, `datamart` y exportaciones, distinguiendo fallas críticas de advertencias de calidad. No debe declararse que estas fases produjeron resultados hasta ejecutarlas en Databricks.

## Restricciones

- Limitar todo cambio del proyecto a `Proyecto_3er_Parcial`.
- No versionar credenciales, tokens, secretos, archivos `.env`, configuraciones locales ni datasets descargados.
- Conservar `docs/asignacion.xlsx` y `docs/rubrica.pdf` únicamente como referencias locales, sin versionarlos.
- No descargar fuentes a la computadora local; la ingesta y el almacenamiento operativo se realizarán en Databricks.
- No eliminar valores atípicos automáticamente: documentar su diagnóstico y justificar todo filtro.
- Evitar afirmaciones causales cuando el análisis sea descriptivo o comparativo.
