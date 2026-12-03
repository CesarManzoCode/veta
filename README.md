# veta

Motor SQL analítico columnar escrito desde cero en Rust: partes inmutables ordenadas por clave primaria con índice disperso, códecs de columna y compresor propios, fusión en segundo plano con recuperación tras `kill -9`, ejecución vectorizada y multihilo, optimizador con estadísticas de cardinalidad, y lectura y escritura propias de Parquet. Su exactitud y su tiempo se miden contra ClickHouse 26.8.34.13 y DuckDB 2.0.0 en la misma máquina, sobre ClickBench (43 consultas, 10 M filas de `hits`) y TPC-H (22 consultas, SF1 y SF10).

Lo que el proyecto no demuestra está en [LIMITATIONS.md](LIMITATIONS.md).

<p align="center"><img src=".github/media/veta-plan.webp" alt="EXPLAIN ANALYZE de una consulta de veta, filas estimadas contra reales: el scan esperaba la tabla entera y el índice disperso se saltó los gránulos fuera del rango de la clave." width="70%"></p>

<sub>Un plan con filas estimadas contra reales, de la demo de <code>veta sql --explain-analyze</code> · Imagen del <a href="https://cesarmanzo-portafolio.vercel.app/projects/veta">portafolio</a>.</sub>

<p align="center"><img src=".github/media/veta-flujo.webp" alt="De la carga a la ejecución: veta load, partes con un archivo por columna, fusión, optimizador y ejecución vectorizada." width="100%"></p>

<sub>De la carga a la ejecución, como lo documenta este repositorio · Imagen del <a href="https://cesarmanzo-portafolio.vercel.app/projects/veta">portafolio</a>.</sub>

## Estado

| Fase | Contenido | Estado |
|---|---|---|
| K0 | Fundación: contrato, investigación con fuentes fijadas, plan y comando de chequeo | Cerrada |
| K1 | Almacenamiento, códecs, lectura Parquet, SQL de una tabla y ClickBench igual a ClickHouse y DuckDB | Cerrada |
| K2 | Subconsultas, joins, optimizador con cardinalidad, TPC-H y oráculos TLP y encendido/apagado | Cerrada |
| K3 | Fusiones, recuperación tras cortes, detección de corrupción, escritura Parquet y compresión | Cerrada |
| K4 | Rendimiento contra las referencias, memoria, multihilo y catálogo de mutantes | Cerrada |

## Resultados

### Cierre de K4 (2026-11-07)

Los veredictos son de la verificación de cierre sobre `fe51f8c`. Esa corrida solo registró si cada comando cumple su umbral, no sus cifras: no se publica ningún cociente, RSS ni factor de aceleración medido. La columna «Medido» dice qué umbral quedó cumplido.

| Comando | Veredicto | Medido |
|---|---|---|
| `perf clickbench` | PASS | las 43 consultas en veta, ClickHouse y DuckDB, mejor de 3: cada cociente `(t_veta + 0.01) / (t_ref + 0.01)` ≤ 15 y media geométrica ≤ 4, contra ClickHouse y contra DuckDB por separado (recalculados por el checker desde `times.csv`) |
| `perf tpch` | PASS | lo mismo con las 22 consultas de TPC-H SF10 |
| `rss` | PASS | RSS máximo de cada una de las 65 consultas (43 + 22 SF10) ≤ 10 485 760 KB (10 GiB) |
| `threads` | PASS | `T(--threads 1) / T(--threads 12)` ≥ 3.0 sobre la suma de ClickBench |
| `mutants` | PASS | los 6 mutantes de §18 mueren; ninguna feature `mutant-*` está en las features por omisión |
| `all` | PASS | cada comando de §17 en PASS, ninguno en SKIP |
| `make check` | PASS | 667 tests de Rust y 300 del arnés, 0 fallos |

En ese mismo cierre siguen pasando los criterios de K1 (9), K2 (6) y K3 (13) con sus propios checkers.

### Cierre de K3 (2026-11-07)

Los veredictos son de la verificación de cierre. Las cifras de `compressor` y de `make check` son de la corrida anterior sobre el mismo árbol (`02c6d83`). Para los demás comandos solo se registró que cumplen el umbral de la columna «Medido».

| Comando | Veredicto | Medido |
|---|---|---|
| `merge-equivalence` | PASS | `hits` en 100 partes y después de `merge --final`: 43/43 resultados iguales y una sola parte activa |
| `concurrent-reader` | PASS | ≥ 200 iteraciones con `merger` corriendo, sin diferencias ni errores, y menos partes activas al final que al principio |
| `crash-merge` | PASS | ≥ 100 iteraciones de `kill -9` durante `merge --final`, todas correctas tras `recover`, sin `tmp_*`, con ≥ 80 % de cortes con el proceso vivo |
| `crash-insert` | PASS | ≥ 100 iteraciones de `kill -9` durante `load`, ningún lote a medias, con ≥ 80 % de cortes con el proceso vivo |
| `corruption` | PASS | un byte cambiado en cada uno de los 7 tipos de archivo de una parte: la parte queda en `detached/` |
| `parquet-read-duckdb` | PASS | archivos de DuckDB y de parquet-testing con PLAIN, PLAIN_DICTIONARY, RLE_DICTIONARY, RLE, DELTA_BINARY_PACKED, DELTA_LENGTH_BYTE_ARRAY, DELTA_BYTE_ARRAY y BYTE_STREAM_SPLIT, sin comprimir y Snappy, leídos igual que DuckDB |
| `parquet-read-hits` | PASS | los 10 `hits_N.parquet` dan los mismos conteos y sumas que DuckDB |
| `parquet-write-duckdb` | PASS | lo que escribe `veta export` de `hits` y de las 8 tablas de TPC-H SF1 lo lee DuckDB sin diferencias (`EXCEPT ALL` en ambos sentidos) |
| `parquet-write-clickhouse` | PASS | los mismos archivos, leídos por ClickHouse sin diferencias |
| `parquet-stats` | PASS | mín, máx y conteo de NULL de cada column chunk iguales a los que lee y calcula DuckDB |
| `parquet-rowgroup-skip` | PASS | en las 5 consultas sobre `lineitem` SF1 ordenado por `l_shipdate` se leen menos grupos de filas que el total, con el mismo resultado que sin poda |
| `disk-bytes` | PASS | `hits` de veta en una parte ocupa ≤ 1.10 × lo que ocupa en ClickHouse |
| `compressor` | PASS | ratio agregado de `vlz` 6.509 contra 5.008 de `lz4 -b1` (umbral ≥ 1.0×); descompresión agregada 4091.855 MB/s contra 5523.429 MB/s, 0.74× (umbral ≥ 0.33×) |
| `make check` | PASS | todos los tests de Rust y 266 del arnés, 0 fallos |

### Cierre de K2 (2026-11-06)

Los veredictos son de la verificación de cierre. Las cifras son de la corrida anterior sobre el mismo commit (`9586a99`).

| Comando | Veredicto | Medido |
|---|---|---|
| `tpch-verify --sf 1` | PASS | 22/22 iguales a `tpch_answers()` |
| `tpch-verify --sf 10` | PASS | 22/22 iguales a DuckDB 2.0.0 |
| `tlp` | PASS | 1000 consultas, 0 discrepancias, 0 errores |
| `optimizer-oracle` | PASS | 1065 consultas (1000 aleatorias + 65 de los bancos), 0 discrepancias, 0 errores |
| `join-reorder` | PASS | factor `T(syntactic) / T(cost)` = 1.961 sobre TPC-H SF1 (umbral ≥ 1.5), resultados iguales en las 22 |
| `cardinality` | PASS | error q: mediana 1.088 (≤ 2), p90 4.832 (≤ 10), máximo de la suite de NULL 2.005 (≤ 3); conteos iguales a DuckDB |
| `make check` | PASS | 549 tests de Rust y 211 del arnés, 0 fallos |

En ese mismo cierre siguen pasando los 9 criterios de K1, incluidas las comparaciones de ClickBench contra DuckDB y ClickHouse.

### Cierre de K1 (2026-11-04)

Medidos en la máquina del proyecto (Ryzen 5 5600G, 14 GiB visibles):

| Comando | Resultado |
|---|---|
| `clickbench-verify --against duckdb` | PASS, 43/43 iguales a DuckDB 2.0.0 sobre `hits_0..hits_9` (10 M filas) |
| `clickbench-verify --against clickhouse` | PASS, 43/43 iguales a ClickHouse 26.8.34.13 |
| `clickbench-verify --against duckdb --tamper 8` | FAIL, como debe: la comparación detecta la referencia alterada |
| `codec-roundtrip` | PASS, 0 fallos sobre las columnas de `hits` y 2000 columnas aleatorias (semilla 1) |
| `pruning` | PASS: en Q37–Q43 se leen menos gránulos con poda que sin ella, con los mismos resultados |
| `deps` | PASS: `Cargo.lock` solo con paquetes `veta-*`; el arnés solo usa la biblioteca estándar |
| `size` | PASS: el arnés tiene menos líneas que el motor |
| `make check` | 472 tests de Rust y 106 del arnés, 0 fallos |

La línea base de las referencias está en `vault/RESEARCH.md` §5.

## Uso

```sh
make check                      # formato, clippy, tests de Rust y del arnés
python3 -m harness fetch        # descarga única de binarios y datos fijados (necesita red)
python3 -m harness all          # todos los criterios; 77 = falta un binario de referencia
```

El diseño y las decisiones están en `vault/CONTRACT.md`.

## Licencia

Apache-2.0. Las consultas y esquemas de ClickBench (CC BY-NC-SA 4.0) y las consultas TPC-H de DuckDB (MIT) no se distribuyen aquí: el arnés las descarga en revisiones fijadas.
