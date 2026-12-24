<p align="center"><a href="README.md">🇧🇷 Português</a> · <b>🇺🇸 English</b> · <a href="README.es.md">🇪🇸 Español</a></p>

# StratGraph

Strategic route optimization on digital game maps modeled as **Layered Weighted Digraphs**, balancing physical traversal time/difficulty, strategic detouring for weapon acquisition (*power-up* $L_0 \to L_1$), and item collection with **TAS (*Tool-Assisted Speedrun*)**-style execution.

> Final Project for the **Tree Structures and Graph Theory** course (Prof. Michel Pires da Silva — UFCI-MG).
>
> * **Authors:** Heitor Henrique Zonho, Kairo Henrique Ferreira Martins, and Michel Pires da Silva
> * **Official Repository (GitHub):** https://github.com/KairoHenrique/StratGraph
> * **Official Published Dataset (Zenodo):** https://doi.org/10.5281/zenodo.24147071 (`https://zenodo.org/records/24147071`)

## Repository Structure

```text
├── src/                  # Algorithmic core in Python 3.12 (standard library only)
├── docs/                 # Technical documentation, mathematical modeling, and execution guides
├── datasets/             # Processed maps in CSV (Celeste, Cuphead, and synthetic benchmarks)
├── scripts/              # Physics A* extractors, benchmarks, charts, 2D simulator, TAS exporter, and mods
├── tas/                  # CelesteTAS scripts (.tas, 60 FPS) by chapter for validation in Everest / Celeste Studio
├── mods/                 # Optional C# visual HUD mods (F5/F6) — focused on manual visual guidance (Cuphead / legacy)
├── tests/                # Automated unit and integration tests (17 tests, 100% offline)
├── results/              # Experimental results (CSV/JSON), HTML5 simulator, .zip packages, and Gephi
│   └── gephi/            # 66 GEXF graphs + unified graphs (Celeste, Cuphead, and General)
└── article/              # LaTeX scientific paper (IEEE Conference Template), references, and figures
```

See [docs/plano_implementacao.md](docs/plano_implementacao.md) for the full plan, [docs/INDICE.md](docs/INDICE.md) for the document index, [docs/arquitetura_e_modelagem.md](docs/arquitetura_e_modelagem.md) for the mathematical modeling, [docs/gephi_guia.md](docs/gephi_guia.md) for the Gephi guide, [docs/roteiro_defesa_pitch.md](docs/roteiro_defesa_pitch.md) for the 10-minute oral presentation script, and [docs/execucao_linux_windows.md](docs/execucao_linux_windows.md) for the execution guide.

## Cross-Platform Execution (Linux Ubuntu 24.04 and Windows)

The **StratGraph** core (`src/`) is **100% generic, game- and engine-agnostic**, and uses **exclusively the Python 3.12 standard library**, running on both **Linux (Ubuntu 24.04)** and **Windows** without compilation or external dependencies on any dataset in `vertices.csv` and `arestas.csv` format:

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

## Graph Visualization in Gephi (.gexf)

StratGraph automatically exports layered weighted digraphs to the standard **GEXF 1.2** format ([`scripts/export_gephi.py`](scripts/export_gephi.py)), 100% compatible with **Gephi 0.9.x and 0.10.x**, with nodes colored by functional role (`INICIO`, `FIM`, `ARMA`, `COLETAVEL`, `COMUM`), non-overlapping topological 2D layout, and optimal route edges highlighted in orange:

* **Unified Graphs by Game:**
  * [`results/gephi/stratgraph_celeste_all.gexf`](results/gephi/stratgraph_celeste_all.gexf): all **8 chapters of *Celeste*** combined in a grid (429 nodes, 827 edges).
  * [`results/gephi/stratgraph_cuphead_all.gexf`](results/gephi/stratgraph_cuphead_all.gexf): all **6 *Run-and-Gun* stages of *Cuphead*** combined in a grid (152 nodes, 300 edges).
  * [`results/gephi/stratgraph_unified_all.gexf`](results/gephi/stratgraph_unified_all.gexf): all 22 datasets combined in a general overview grid.
* **Trio per Individual Stage/Instance (66 files):** for each dataset in `datasets/`, generates `<instancia>_base.gexf`, `<instancia>_optimal_route.gexf`, and `<instancia>_layered.gexf` (layered space $L_0 \to L_1$ with interlayer transition).
* **CLI Commands for Export:**
  ```bash
  python -m scripts.export_gephi --all       # Exports all 66 individual + unified graphs
  python -m scripts.export_gephi --celeste   # Exports only unified Celeste
  python -m scripts.export_gephi --cuphead   # Exports only unified Cuphead
  python -m scripts.export_gephi --unified   # Exports all unified graphs
  ```
See the [Gephi Visualization Guide](docs/gephi_guia.md) for step-by-step instructions on how to open, configure, and present it to the evaluation committee.

## 2D Visual Simulator, CelesteTAS Export, and HUD Guide (*Celeste* & *Cuphead*)

> **Note for academic evaluation:** The evaluator does **not** need the games, Everest, or CelesteTAS installed. The entire Python engine (`src/`), the extracted graphs (`datasets/`), and the tests (`tests/`) run completely *offline* in the Ubuntu 24.04 / Windows terminal.

* **Interactive 2D Visual Simulator (HTML5 Canvas — Linux and Windows):**
  Animates the **BFS**, **DFS *Branch-and-Bound***, **Dijkstra `--no-contract`**, and **StratGraph ($L_0 \to L_1$ + Dead-End Contraction)** agents traversing the real physical *waypoints* ($A^*$ in state space on the 8×8 `<solids>` grid of *Celeste* and platforms of *Cuphead*):
  ```bash
  python -m scripts.simulate_route --open
  ```
* **CelesteTAS 60 FPS Export ([`scripts/export_celeste_tas.py`](scripts/export_celeste_tas.py) → [`tas/celeste/`](tas/celeste/README_CELESTETAS.md)):**
  Converts the optimal routes (`stratgraph` vs `bfs`) of all 8 *Celeste* chapters into syntactically validated `.tas` files (60 FPS) for use in **Everest + CelesteTAS (`CelesteStudio.exe`)**, using `#lvl_<sala>` labels and `console load <id> <sala>` (`Unsafe`) anchors per room segment:
  ```bash
  python -m scripts.export_celeste_tas
  ```
* **Live Closed-Loop Synthesizer for Chapter 1 ([`scripts/solve_live_celeste_tas.py`](scripts/solve_live_celeste_tas.py) + [`scripts/celeste_sim.py`](scripts/celeste_sim.py)):**
  Executes the **StratGraph** route step by step against **Everest + CelesteTAS DebugRC** (`http://localhost:32270/`) with a 60 FPS sliding horizon, rolling `SaveState`/`ClearState`, real 1-*dash* rule (including restriction on winged strawberries), real collision, and immediate death pruning. In the full Chapter 1 test (`1_forsaken_city` → dedicated artifact [`tas/celeste/1_forsaken_city_live.tas`](tas/celeste/1_forsaken_city_live.tas) and report [`results/live_celeste_ch1_validation.json`](results/live_celeste_ch1_validation.json), separate from the *offline* exports `*_{bfs,stratgraph}.tas`), it traversed all **51 room visits** up to `lvl_end` in **16,492 frames** with **0 deaths**, **26 continuous transitions**, **24 clean resumes via `console load`**, and **4 strawberries confirmed in-engine**:
  ```bash
  python -m scripts.solve_live_celeste_tas --chapter 1_forsaken_city --alpha 0.05
  ```
* **Optional *In-Game* Visual HUD Guide Mod (Steam / Windows — *Cuphead* focus):**
  Since *Cuphead* lacks an equivalent tool to *CelesteTAS*, [`mods/cuphead_stratgraph/`](mods/cuphead_stratgraph/StratGraphCupheadHud.cs) provides passive on-screen route drawing (`F5` toggles the HUD and `F6` switches between `StratGraph` vs `BFS`). For *Celeste*, keep the vanilla binary restored when using **Everest + CelesteTAS**:
  ```powershell
  # Build DLLs / install HUD and ensure clean vanilla Celeste.exe for Everest + CelesteTAS
  python -m scripts.build_mods
  python -m scripts.build_mods --uninstall-celeste
  ```

### Optional dependencies (paper charts and tests)

```bash
pip install -r requirements-dev.txt
python -m pytest -v    # 17 automated tests (100% offline; generates results/ if missing in a clean clone)
```

## Experimental Results (14 Real Stages, $\alpha = 0.05$)

Thanks to **iterative topological dead-end contraction** (`contract_dead_ends`), **BFS**, **DFS *Branch-and-Bound***, and **StratGraph (Layered Dijkstra $L_0 \to L_1$)** capture **100% of the collectibles across the 14 real stages** (where optional items lie in terminal alcoves or along the traversed backbone; in synthetic graphs with parallel cycles, full coverage is guaranteed only for terminal leaves associated with visited vertices). Even when comparing by raw **Real Cost** (without $\alpha$ weighting), StratGraph significantly reduces traversal cost compared to BFS:

| Instance (*Celeste* / *Cuphead*) | $\|V\| \to \|V'\|$ | BFS Real | StratGraph Real (Real Red.) | BFS Effective | StratGraph Effective ($w$ Red.) | Items (`B/D/--no-contract`) | Dijkstra Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| *Celeste* `1_forsaken_city` | $38 \to 21$ | 746.7 | **664.1** (**-11.1%**) | 533.11 | **466.51** (-12.5%) | **21 / 21** / 9 | 0.045 ms |
| *Celeste* `2_old_site` | $33 \to 9$ | 2,440.5 | **1,385.2** (**-43.2%**) | 845.38 | **472.96** (-44.1%) | **18 / 18** / 1 | 0.022 ms |
| *Celeste* `3_celestial_resort` | $65 \to 23$ | 2,540.4 | **1,456.2** (**-42.7%**) | 989.27 | **545.49** (-44.9%) | **24 / 24** / 7 | 0.056 ms |
| *Celeste* `4_golden_ridge` | $49 \to 35$ | 1,549.2 | **1,019.0** (**-34.2%**) | 936.94 | **557.80** (-40.5%) | **29 / 29** / 16 | 0.089 ms |
| *Celeste* `5_mirror_temple` | $45 \to 15$ | 1,981.7 | **1,234.0** (**-37.7%**) | 742.08 | **442.91** (-40.3%) | **22 / 22** / 1 | 0.041 ms |
| *Celeste* `6_reflection` | $63 \to 48$ | 910.5 | **447.3** (**-50.9%**) | 882.59 | **419.39** (-52.5%) | **2 / 2** / 0 | 0.117 ms |
| *Celeste* `7_summit` | $97 \to 63$ | 3,308.3 | **1,715.6** (**-48.1%**) | 2,395.30 | **1,229.26** (-48.7%) | **41 / 41** / 19 | 0.174 ms |
| *Celeste* `9_core` | $39 \to 30$ | 835.3 | **497.4** (**-40.4%**) | 651.12 | **343.94** (-47.2%) | **7 / 7** / 2 | 0.081 ms |
| *Cuphead* `1_1f_forest_follies` | $26 \to 21$ | 611.5 | **267.7** (**-56.2%**) | 490.90 | **210.04** (-57.2%) | **5 / 5** / 0 | 0.064 ms |
| *Cuphead* `1_2f_treetop_trouble` | $26 \to 21$ | 1,478.5 | **497.2** (**-66.4%**) | 1,252.62 | **402.21** (-67.9%) | **5 / 5** / 0 | 0.063 ms |
| *Cuphead* `2_1f_funfair_fever` | $26 \to 21$ | 577.9 | **257.8** (**-55.4%**) | 461.91 | **205.22** (-55.6%) | **5 / 5** / 0 | 0.073 ms |
| *Cuphead* `2_2f_funhouse_frazzle` | $26 \to 21$ | 2,100.5 | **666.9** (**-68.3%**) | 1,662.24 | **532.88** (-67.9%) | **5 / 5** / 0 | 0.061 ms |
| *Cuphead* `3_1f_perilous_piers` | $22 \to 17$ | 1,246.4 | **411.3** (**-67.0%**) | 968.22 | **320.71** (-66.9%) | **5 / 5** / 0 | 0.038 ms |
| *Cuphead* `3_2f_rugged_ridge` | $26 \to 21$ | 1,268.1 | **540.5** (**-57.4%**) | 1,059.72 | **429.17** (-59.5%) | **5 / 5** / 0 | 0.060 ms |

## License

This project is distributed under the **MIT** license — see the [LICENSE](LICENSE) file for more details.
