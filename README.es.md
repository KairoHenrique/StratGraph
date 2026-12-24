<p align="center"><a href="README.md">🇧🇷 Português</a> · <a href="README.en.md">🇺🇸 English</a> · <b>🇪🇸 Español</b></p>

# StratGraph

Optimización de rutas estratégicas en mapas de videojuegos modelados como **Dígrafos Ponderados Expandidos en Capas**, equilibrando tiempo/dificultad física de travesía, desvío estratégico para obtención de arma (*power-up* $L_0 \to L_1$) y recolección de ítems con ejecución estilo **TAS (*Tool-Assisted Speedrun*)**.

> Trabajo Final de la asignatura **Estructuras en Árboles y Teoría de Grafos** (Prof. Michel Pires da Silva — UFCI-MG).
>
> * **Autores:** Heitor Henrique Zonho, Kairo Henrique Ferreira Martins y Michel Pires da Silva
> * **Repositorio Oficial (GitHub):** https://github.com/KairoHenrique/StratGraph
> * **Dataset Oficial Publicado (Zenodo):** https://doi.org/10.5281/zenodo.24147071 (`https://zenodo.org/records/24147071`)

## Estructura del Repositorio

```text
├── src/                  # Núcleo algorítmico en Python 3.12 (solo biblioteca estándar)
├── docs/                 # Documentación técnica, modelado matemático y guías de ejecución
├── datasets/             # Mapas procesados en CSV (Celeste, Cuphead y benchmarks sintéticos)
├── scripts/              # Extractores A* físicos, benchmarks, gráficos, simulador 2D, exportador TAS y mods
├── tas/                  # Scripts CelesteTAS (.tas, 60 FPS) por capítulo para validación en Everest / Celeste Studio
├── mods/                 # Mods C# opcionales de HUD visual (F5/F6) — enfoque en guía visual manual (Cuphead / legado)
├── tests/                # Pruebas unitarias y de integración automatizadas (17 pruebas 100% offline)
├── results/              # Resultados experimentales (CSV/JSON), simulador HTML5, paquetes .zip y Gephi
│   └── gephi/            # 66 grafos GEXF + grafos unificados (Celeste, Cuphead y General)
└── article/              # Artículo científico LaTeX (IEEE Conference Template), referencias y figuras
```

Consulte [docs/plano_implementacao.md](docs/plano_implementacao.md) para el plan completo, [docs/INDICE.md](docs/INDICE.md) para el índice de documentos, [docs/arquitetura_e_modelagem.md](docs/arquitetura_e_modelagem.md) para el modelado matemático, [docs/gephi_guia.md](docs/gephi_guia.md) para la guía de Gephi, [docs/roteiro_defesa_pitch.md](docs/roteiro_defesa_pitch.md) para el guion de la presentación oral de 10 min y [docs/execucao_linux_windows.md](docs/execucao_linux_windows.md) para la guía de ejecución.

## Ejecución Multiplataforma (Linux Ubuntu 24.04 y Windows)

El núcleo de **StratGraph** (`src/`) es **100% genérico, agnóstico a juegos o motores** y utiliza **exclusivamente la biblioteca estándar de Python 3.12**, funcionando tanto en **Linux (Ubuntu 24.04)** como en **Windows** sin compilación ni dependencias externas sobre cualquier dataset en formato `vertices.csv` y `arestas.csv`:

```bash
# Linux (Ubuntu 24.04)
python3 -m src.main --dataset datasets/sample_toy --alpha 0.5
python3 -m src.main --dataset datasets/celeste/1_forsaken_city --alpha 0.05
python3 -m src.main --dataset datasets/cuphead/1_1f_forest_follies --alpha 0.05

# Windows (PowerShell / CMD)
python -m src.main --dataset datasets/sample_toy --alpha 0.5
python -m src.main --dataset datasets/celeste/1_forsaken_city --alpha 0.05
python -m src.main --dataset datasets/cuphead/1_1f_forest_follies --alpha 0.05
```

## Visualización de Grafos en Gephi (.gexf)

StratGraph exporta automáticamente los dígrafos ponderados en capas al formato estándar **GEXF 1.2** ([`scripts/export_gephi.py`](scripts/export_gephi.py)), 100% compatible con **Gephi 0.9.x y 0.10.x**, con nodos coloreados por rol funcional (`INICIO`, `FIM`, `ARMA`, `COLETAVEL`, `COMUM`), disposición 2D topológica sin superposición y aristas de la ruta óptima destacadas en naranja:

* **Grafos Unificados por Juego:**
  * [`results/gephi/stratgraph_celeste_all.gexf`](results/gephi/stratgraph_celeste_all.gexf): los **8 capítulos de *Celeste*** reunidos en cuadrícula (429 nodos, 827 aristas).
  * [`results/gephi/stratgraph_cuphead_all.gexf`](results/gephi/stratgraph_cuphead_all.gexf): las **6 fases *Run-and-Gun* de *Cuphead*** reunidas en cuadrícula (152 nodos, 300 aristas).
  * [`results/gephi/stratgraph_unified_all.gexf`](results/gephi/stratgraph_unified_all.gexf): todos los 22 datasets reunidos en cuadrícula panorámica general.
* **Trío por Fase/Instancia Individual (66 archivos):** para cada dataset en `datasets/`, genera `<instancia>_base.gexf`, `<instancia>_optimal_route.gexf` y `<instancia>_layered.gexf` (espacio en capas $L_0 \to L_1$ con transición intercapas).
* **Comandos CLI para Exportación:**
  ```bash
  python -m scripts.export_gephi --all       # Exporta todos los 66 grafos individuales + unificados
  python -m scripts.export_gephi --celeste   # Exporta solo Celeste unificado
  python -m scripts.export_gephi --cuphead   # Exporta solo Cuphead unificado
  python -m scripts.export_gephi --unified   # Exporta todos los grafos unificados
  ```
Consulte la [Guía de Visualización en Gephi](docs/gephi_guia.md) para instrucciones paso a paso de cómo abrir, configurar y presentar ante el tribunal.

## Simulador Visual 2D, Exportación CelesteTAS y Guía HUD (*Celeste* & *Cuphead*)

> **Nota para evaluación académica:** El evaluador **no** necesita tener instalados los juegos, Everest ni CelesteTAS. Todo el motor en Python (`src/`), los grafos extraídos (`datasets/`) y las pruebas (`tests/`) se ejecutan íntegramente *offline* en la terminal de Ubuntu 24.04 / Windows.

* **Simulador Visual Interactivo 2D (HTML5 Canvas — Linux y Windows):**
  Anima los agentes de **BFS**, **DFS *Branch-and-Bound***, **Dijkstra `--no-contract`** y **StratGraph ($L_0 \to L_1$ + Contracción de Callejones)** recorriendo los *waypoints* físicos reales ($A^*$ en espacio de estados en la cuadrícula 8×8 `<solids>` de *Celeste* y plataformas de *Cuphead*):
  ```bash
  python -m scripts.simulate_route --open
  ```
* **Exportación CelesteTAS 60 FPS ([`scripts/export_celeste_tas.py`](scripts/export_celeste_tas.py) → [`tas/celeste/`](tas/celeste/README_CELESTETAS.md)):**
  Convierte las rutas óptimas (`stratgraph` vs `bfs`) de los 8 capítulos de *Celeste* en archivos `.tas` (60 FPS) validados sintácticamente para su uso en **Everest + CelesteTAS (`CelesteStudio.exe`)**, utilizando etiquetas `#lvl_<sala>` y anclas `console load <id> <sala>` (`Unsafe`) por segmento de sala:
  ```bash
  python -m scripts.export_celeste_tas
  ```
* **Sintetizador Closed-Loop En Vivo para Capítulo 1 ([`scripts/solve_live_celeste_tas.py`](scripts/solve_live_celeste_tas.py) + [`scripts/celeste_sim.py`](scripts/celeste_sim.py)):**
  Ejecuta la ruta de **StratGraph** paso a paso contra **Everest + CelesteTAS DebugRC** (`http://localhost:32270/`) con horizonte deslizante a 60 FPS, `SaveState`/`ClearState` rotativos, regla real de 1 *dash* (incluyendo prohibición en fresas aladas), colisión real y poda inmediata de muertes. En la prueba completa del Capítulo 1 (`1_forsaken_city` → artefacto dedicado [`tas/celeste/1_forsaken_city_live.tas`](tas/celeste/1_forsaken_city_live.tas) e informe [`results/live_celeste_ch1_validation.json`](results/live_celeste_ch1_validation.json), separados de las exportaciones *offline* `*_{bfs,stratgraph}.tas`), recorrió todas las **51 visitas de sala** hasta `lvl_end` en **16.492 fotogramas** con **0 muertes**, **26 transiciones continuas**, **24 reanudaciones limpias vía `console load`** y **4 fresas confirmadas en el motor**:
  ```bash
  python -m scripts.solve_live_celeste_tas --chapter 1_forsaken_city --alpha 0.05
  ```
* **Mod Opcional de Guía Visual HUD *In-Game* (Steam / Windows — enfoque *Cuphead*):**
  Como *Cuphead* no posee una herramienta equivalente a *CelesteTAS*, [`mods/cuphead_stratgraph/`](mods/cuphead_stratgraph/StratGraphCupheadHud.cs) ofrece trazado pasivo de la ruta en pantalla (`F5` muestra/oculta el HUD y `F6` alterna `StratGraph` vs `BFS`). Para *Celeste*, mantenga el binario vanilla restaurado al usar **Everest + CelesteTAS**:
  ```powershell
  # Compilar DLLs / instalar HUD y garantizar Celeste.exe vanilla limpio para Everest + CelesteTAS
  python -m scripts.build_mods
  python -m scripts.build_mods --uninstall-celeste
  ```

### Dependencias opcionales (gráficos del artículo y pruebas)

```bash
pip install -r requirements-dev.txt
python -m pytest -v    # 17 pruebas automatizadas (100% offline; genera results/ si falta en un clon limpio)
```

## Resultados Experimentales (14 Fases Reales, $\alpha = 0{,}05$)

Gracias a la **contracción topológica iterativa de callejones sin salida** (`contract_dead_ends`), **BFS**, **DFS *Branch-and-Bound*** y **StratGraph (Dijkstra en Capas $L_0 \to L_1$)** capturan el **100% de los coleccionables en las 14 fases reales** (donde los ítems opcionales quedan en alcobas terminales o sobre el eje recorrido; en grafos sintéticos con ciclos paralelos, se garantiza cobertura integral únicamente de las hojas terminales asociadas a los vértices visitados). Incluso comparando por el **Costo Real** bruto (sin ponderación por $\alpha$), StratGraph reduce expresivamente el costo de travesía frente a BFS:

| Instancia (*Celeste* / *Cuphead*) | $\|V\| \to \|V'\|$ | BFS Real | StratGraph Real (Red. Real) | BFS Efectivo | StratGraph Efectivo (Red. $w$) | Ítems (`B/D/--no-contract`) | Tiempo Dijkstra |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| *Celeste* `1_forsaken_city` | $38 \to 21$ | 746,7 | **664,1** (**-11,1%**) | 533,11 | **466,51** (-12,5%) | **21 / 21** / 9 | 0,045 ms |
| *Celeste* `2_old_site` | $33 \to 9$ | 2.440,5 | **1.385,2** (**-43,2%**) | 845,38 | **472,96** (-44,1%) | **18 / 18** / 1 | 0,022 ms |
| *Celeste* `3_celestial_resort` | $65 \to 23$ | 2.540,4 | **1.456,2** (**-42,7%**) | 989,27 | **545,49** (-44,9%) | **24 / 24** / 7 | 0,056 ms |
| *Celeste* `4_golden_ridge` | $49 \to 35$ | 1.549,2 | **1.019,0** (**-34,2%**) | 936,94 | **557,80** (-40,5%) | **29 / 29** / 16 | 0,089 ms |
| *Celeste* `5_mirror_temple` | $45 \to 15$ | 1.981,7 | **1.234,0** (**-37,7%**) | 742,08 | **442,91** (-40,3%) | **22 / 22** / 1 | 0,041 ms |
| *Celeste* `6_reflection` | $63 \to 48$ | 910,5 | **447,3** (**-50,9%**) | 882,59 | **419,39** (-52,5%) | **2 / 2** / 0 | 0,117 ms |
| *Celeste* `7_summit` | $97 \to 63$ | 3.308,3 | **1.715,6** (**-48,1%**) | 2.395,30 | **1.229,26** (-48,7%) | **41 / 41** / 19 | 0,174 ms |
| *Celeste* `9_core` | $39 \to 30$ | 835,3 | **497,4** (**-40,4%**) | 651,12 | **343,94** (-47,2%) | **7 / 7** / 2 | 0,081 ms |
| *Cuphead* `1_1f_forest_follies` | $26 \to 21$ | 611,5 | **267,7** (**-56,2%**) | 490,90 | **210,04** (-57,2%) | **5 / 5** / 0 | 0,064 ms |
| *Cuphead* `1_2f_treetop_trouble` | $26 \to 21$ | 1.478,5 | **497,2** (**-66,4%**) | 1.252,62 | **402,21** (-67,9%) | **5 / 5** / 0 | 0,063 ms |
| *Cuphead* `2_1f_funfair_fever` | $26 \to 21$ | 577,9 | **257,8** (**-55,4%**) | 461,91 | **205,22** (-55,6%) | **5 / 5** / 0 | 0,073 ms |
| *Cuphead* `2_2f_funhouse_frazzle` | $26 \to 21$ | 2.100,5 | **666,9** (**-68,3%**) | 1.662,24 | **532,88** (-67,9%) | **5 / 5** / 0 | 0,061 ms |
| *Cuphead* `3_1f_perilous_piers` | $22 \to 17$ | 1.246,4 | **411,3** (**-67,0%**) | 968,22 | **320,71** (-66,9%) | **5 / 5** / 0 | 0,038 ms |
| *Cuphead* `3_2f_rugged_ridge` | $26 \to 21$ | 1.268,1 | **540,5** (**-57,4%**) | 1.059,72 | **429,17** (-59,5%) | **5 / 5** / 0 | 0,060 ms |

## Licencia

Este proyecto se distribuye bajo la licencia **MIT** — consulte el archivo [LICENSE](LICENSE) para más detalles.
