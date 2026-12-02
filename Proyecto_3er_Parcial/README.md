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
- `exports/`: cuatro resultados agregados finales para Tableau.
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

## Fase 3 — exploración y perfilamiento validada

- `crashes_2025_raw`: 85,559 filas y 33 columnas; `service_requests_traffic_signal_2025_raw`: 47,998 filas y 52 columnas.
- Ambas fuentes tienen cero claves nulas, duplicados, fechas inválidas o registros fuera de 2025.
- Se identificaron 8,888 siniestros con peatones y 9,253 peatones afectados.
- Se documentaron nulos de distrito, ZIP y coordenadas, incluidos 1,915 crashes con coordenadas `(0,0)`.
- La integración se limita a comparaciones agregadas por distrito; no hay unión fila a fila entre crashes y 311.

## Fases 4–6 — ejecutadas y validadas en Databricks

Las fases de limpieza, datamart, exportación y validación superaron las validaciones críticas. El flujo preserva los 85,559 siniestros originales en `stage`, selecciona 8,888 siniestros peatonales y suma 9,253 peatones afectados. Se procesaron 47,998 quejas de señalización; 47,731 corresponden a los cinco distritos válidos usados en la comparación distrital.

Se conservaron `UNKNOWN` y las filas con advertencias para conciliación y trazabilidad. La ejecución mostró advertencias de calidad sobre métricas nulas o negativas e inconsistencias entre peatones y personas; no se eliminaron ni corrigieron automáticamente esos registros.

## Fase 7 — dashboard Tableau integrado

`tableau/Movilidad_Peatonal_NYC_2025.twbx` contiene el dashboard con las cuatro visualizaciones requeridas. El paquete ZIP es íntegro e incluye un archivo `.twb` y cuatro extractos `.hyper` empaquetados. La definición del libro contiene referencias a `Descriptor` y a filtros; la interacción del filtro debe verificarse manualmente en Tableau antes de la entrega.

Los cuatro CSV agregados finales son:

- `exports/pedestrian_crashes_monthly_2025.csv`
- `exports/pedestrians_affected_by_borough_2025.csv`
- `exports/traffic_signal_complaints_2025.csv`
- `exports/borough_comparison_2025.csv`

## Reproducción y limitaciones

1. En Databricks, ejecute las fases del notebook en orden: ingesta (solo si se necesita reconstruir `stage`), exploración, limpieza, datamart/exportación y validación.
2. Confirme que las validaciones críticas terminan correctamente antes de usar las exportaciones.
3. Abra el archivo `.twbx` en Tableau y valide manualmente filtros, etiquetas, fuentes y comportamiento del dashboard.

El análisis es descriptivo: una concentración simultánea de siniestros y quejas no demuestra causalidad. Las coordenadas inválidas se tratan como ausencia para fines analíticos, sin eliminar filas, y `UNKNOWN` se conserva para conciliar totales.

## Pendientes finales

- Presentación del compañero.
- Verificaciones manuales del dashboard y de los materiales de entrega.
- Entrega final.
