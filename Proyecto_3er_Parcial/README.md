# Cruces peatonales y siniestros

Proyecto final de **Tópicos de Big Data** sobre la concentración de siniestros con peatones y quejas de señalización vial en Nueva York durante 2025.

**Integrantes:** Víctor Sebastien Dávalos León y Jonathan Abraham Bonifacio Moreno.

## Objetivo

Identificar dónde se concentraron los siniestros con peatones y las quejas sobre señalización vial durante 2025 mediante un flujo de procesamiento en Databricks y un dashboard en Tableau.

## Fuentes

- [Motor Vehicle Collisions – Crashes](https://data.cityofnewyork.us/d/h9gi-nx95)
- [NYC 311 Service Requests](https://data.cityofnewyork.us/d/erm2-nwe9)

## Organización

- `docs/`: rúbrica y asignación del proyecto.
- `notebooks/Proyecto_Final_BigData.ipynb`: notebook principal de Databricks, ampliable por fases.
- `exports/`: resultados agregados para Tableau; no versionar datos generados.
- `tableau/`: materiales del dashboard.
- `presentation/`: materiales de la presentación final.

El procesamiento seguirá la arquitectura **stage → clean → datamart** en Databricks. Las fuentes y datos operativos no se almacenarán localmente en este repositorio.

## Fase 2 — fuentes e ingesta

### Implementado

- El notebook principal documenta y consulta las APIs oficiales SODA de NYPD Crashes (`h9gi-nx95`) y NYC 311 (`erm2-nwe9`).
- Configura un catálogo propio, los esquemas `stage`, `clean` y `datamart`, y un volumen administrado para archivos JSON crudos.
- Extrae todos los crashes de 2025 y las solicitudes 311 de 2025 con `complaint_type = 'Traffic Signal Condition'`, con límites temporales inclusivo/exclusivo: `[2025-01-01, 2026-01-01)`.
- Conserva todas las columnas publicadas por los metadatos en las tablas Delta de `stage` y guarda cada página cruda en una ruta separada por `ingestion_run_id`.
- Las fuentes son públicas y la ejecución ocurre dentro de Databricks; no se usan `.env`, `.env.example`, tokens ni credenciales en el notebook.
- Usa cursor textual ordenado por las claves oficiales `collision_id` y `unique_key`, con timeout y reintentos acotados.
- Tras descargar, lee exclusivamente los JSON del `ingestion_run_id` actual y valida conteos, claves únicas no nulas, cobertura temporal y categoría 311 antes de publicar.
- Reemplaza por `overwrite` la tabla Delta completa únicamente después de las validaciones; si una falla, conserva la tabla anterior y los JSON históricos no se eliminan.

El criterio de peatones queda documentado para una fase posterior de `clean`: siniestros con al menos una persona peatona lesionada o fallecida (`number_of_pedestrians_injured > 0 OR number_of_pedestrians_killed > 0`). No se aplica aún en stage.

### Resultados reales verificados — fase 2 completada

La ejecución se verificó en Databricks Free Edition: conectividad SODA y Unity Catalog correctos; conteos de API, descarga, validación y tablas Delta coincidentes.

| Tabla stage | Páginas JSON | Registros |
|---|---:|---:|
| `crashes_2025_raw` | 9 | 85,559 |
| `service_requests_traffic_signal_2025_raw` | 5 | 47,998 |
| **Total** | **14** | **133,557** |

## Fase 3 — exploración y perfilamiento

### Implementado, pendiente de ejecución y validación

- El notebook incluye una sección autónoma de solo lectura sobre las tablas Delta de `stage`; puede ejecutarse después de reiniciar el cómputo sin repetir la ingesta.
- Perfila dimensiones, esquema, tipos, nulos y vacíos con cantidades y porcentajes, claves nulas, claves duplicadas y filas completamente duplicadas por separado.
- Diagnostica cobertura temporal con `TRY_CAST`, distribuciones mensuales y distritales limitadas, categorías relevantes, coordenadas y valores numéricos atípicos sin limpiar ni excluir registros.
- Distingue los siniestros con peatones de los peatones afectados y documenta que la integración posterior será una comparación de agregados por `borough`, no una unión fila a fila.

Los resultados y hallazgos de esta fase permanecen pendientes de ejecución y validación en Databricks. Las reglas de limpieza se definirán únicamente después de revisar esa evidencia.
