# Spikeinterface pipeline

**A spike sorting pipeline for extracellular electrophysiology, built on [SpikeInterface](https://spikeinterface.readthedocs.io/).** One notebook for SpikeGLX, Open Ephys, and Multi-Channel Systems (MCS) recordings.

---

## Quick start

1. Open `spikeinterface_pipeline.ipynb`
2. **Set format and paths** — in the first cell, set `FORMAT` and point the matching path variable at your data
3. **Check parameters** — in the second cell, review the sorter and filter settings, set `manual_probe_file` if your recording has no embedded geometry, and start with `test_duration_s = 3` for a quick test (use `None` for the full recording)
4. **Kernel → Restart & Run All**

> Only the first two cells need editing. Everything else runs automatically, and all outputs land in `base_folder/`.

---

## Requirements

```
spikeinterface[full]
numpy  matplotlib  pandas  scipy  probeinterface
h5py          # MCS .h5 files
neo           # Open Ephys
```

**Spike sorters** (install separately): KiloSort 4, MountainSort 5, Tridesclous 2, SpykingCircus 2, HerdingSpikes.
**Optional:** `spikeinterface_gui` for the interactive unit viewer, `unitrefine` for manual curation.

---

## Configure

Both editable cells are at the top of the notebook.

### Format and paths

```python
FORMAT = 'mcs'   # 'spikeglx' | 'openephys' | 'mcs'

spikeglx_folder  = Path(r'C:\path\to\recording_g0_imec0')
openephys_folder = Path(r'C:\path\to\openephys_session')
mcs_file         = Path(r'C:\path\to\recording.h5')
```

`base_folder` (where all outputs are saved) is set per-format just below the paths.

### Format-specific settings

| Format | `sorter` | `freq_min` | Notes |
|---|---|---|---|
| SpikeGLX | `kilosort4` | 400 | `stream_name = 'imec0.ap'` — geometry read from the file automatically |
| Open Ephys | `tridesclous2` | 300 | set `stream_name` to your recording node |
| MCS | `mountainsort5` | 200 | `use_raw = False` for `.h5`, `True` for `.raw` |

To list Open Ephys streams: `si.get_neo_streams('openephysbinary', openephys_folder)`.

### Frequency filtering

By default a highpass filter is applied at `freq_min`. To also suppress high-frequency noise, set `freq_max` to switch to a bandpass filter:

```python
freq_max = None    # highpass only (default)
freq_max = 3000.   # bandpass freq_min–3000 Hz
```

### Probe geometry

SpikeGLX files carry their geometry and it is used automatically. MCS and Open Ephys recordings often do not — set `manual_probe_file` to provide it:

```python
manual_probe_file = r'C:\path\to\my_probe.npy'
```

| Format | Notes |
|---|---|
| `.json` | Native probeinterface — full probe info **and wiring** included |
| `.prb` | Legacy klusta / spyking-circus format — full probe info **and wiring** included |
| `.csv` | Two-column (x, y) positions in µm, rows ordered to match the channels — **no wiring info** |
| `.npy` | `(n_channels, 2)` array of (x, y) positions in µm, same row order — **no wiring info** |

If no file is given and none is embedded, the pipeline builds a **dummy probe** so the sorter can still run. Choose its layout with `dummy_probe_type` (`'linear'`, `'tetrode'`, or `'grid'`); channels are then treated with no meaningful spatial relationship. The PROBE SETUP cell prints the channel → position mapping so you can check it before sorting.

### Channel–electrode mapping (optional)

`.json` and `.prb` probe files embed the full channel-to-electrode wiring, so no extra step is needed. For `.csv` and `.npy` files (positions only), the pipeline assumes **identity wiring** — channel 0 maps to electrode 0, channel 1 to electrode 1, and so on. If your physical wiring does not follow this order (e.g. channel 1 is wired to electrode 3), you can supply a separate CSV to set the correct labels:

```python
channel_label_csv = r'C:\path\to\channel_electrode_map.csv'
```

The CSV must have two columns: `channel_id` (matching the IDs printed by the PROBE SETUP cell) and `electrode_label` (the label to assign). Leave `channel_label_csv = None` if your wiring is already correct or already embedded in the probe file you provided.

### Test clipping

```python
test_duration_s = 3      # clip to 3 s for a quick test run
test_duration_s = None   # full recording (default)
```

### Quality filtering

Units are kept only if they pass every threshold:

| Parameter | Default | Meaning |
|---|---|---|
| `amplitude_cutoff_thresh` | `0.1` | Amplitudes not clipped by the detection threshold. Lower = stricter. |
| `isi_violations_ratio_thresh` | `1.0` | Few refractory-period violations. Lower = stricter. |
| `presence_ratio_thresh` | `0.6` | Unit fires throughout the recording. Lower for short/noisy data. |

For short recordings, `amplitude_cutoff` and `presence_ratio` may be NaN — those checks are skipped automatically.

### GUI launchers

All viewers are off by default so **Kernel → Restart & Run All** completes without blocking. Enable them in the second cell when you want to inspect results interactively:

```python
launch_unitrefine_gui = True   # UnitRefine — interactive unit curation
launch_sigui          = True   # SpikeInterface interactive viewer
launch_figpack        = True   # figpack web-based sorting summary (needs: pip install figpack figpack-spike-sorting)
```

### Reuse existing results

The notebook can start from scratch or pick up from work that already exists — useful when a sorting or analyzer was already computed and you want to skip the slow steps.

Set `MODE` in the third editable cell:

| Mode | What it does | Typical time |
|---|---|---|
| `'auto'` | Looks at the folders you provide and decides. **Recommended.** | — |
| `'full'` | Preprocess, sort, and build the analyzer from scratch | Hours |
| `'from_sorting'` | Reuse an existing sorter folder; build the analyzer | 1–3 h (Neuropixels) |
| `'from_analyzer'` | Load an existing analyzer and jump straight to metrics / UnitRefine | Seconds |

The related settings:

- `existing_analyzer_folder` — path to an already-built analyzer (new `spikeinterface_info.json` format, or old `WaveformExtractor` format). Leave `None` to let `reuse_previous_run` handle it.
- `reuse_previous_run` — when `True` (default), automatically picks up the analyzer saved by a previous run of this notebook (`base_folder/analyzer`) so you can re-run without re-sorting.
- `existing_sorting_folder` — path to a sorter output folder to use when there is no analyzer yet.
- `converted_analyzer_folder` — where to write the converted copy when loading an old-format analyzer. Set to `None` to convert in memory only.
- `recompute_extensions` — `False` (default) keeps already-computed waveforms/metrics and only fills in what is missing. `True` recomputes everything.
- `force_resort` — safety switch, `False` by default. Set to `True` only if you deliberately want to re-run the sorter (note: this produces different units from any previous run).

### Phy export

Phy is a desktop curation GUI. The export is off by default; enable it in the second cell:

```python
export_phy = True
```

Output is written to `base_folder/phy/`. Open it with:

```
phy template-gui <base_folder>/phy/params.py
```

Related settings:

| Parameter | Default | Meaning |
|---|---|---|
| `phy_units` | `'all'` | `'all'` exports every sorted unit (for manual curation); `'kept'` exports only units that passed quality filtering |
| `phy_copy_binary` | `True` | Copy preprocessed traces into the Phy folder (self-contained, more disk); `False` points Phy at the existing `preprocess/` binary |
| `phy_compute_pc_features` | `True` | Compute PC features for Phy's feature view; slow on long recordings |
| `phy_overwrite` | `False` | `False` protects an existing Phy folder so manual curation is never accidentally overwritten |

Phy renumbers units as 0..N-1; the mapping back to SpikeInterface unit IDs is in `cluster_si_unit_ids.tsv` inside the Phy folder. If the analyzer has no reachable recording, the export still runs but without traces and PC features.

---

## Outputs

Everything is written inside `base_folder/`:

```
preprocess/            # cached preprocessed binary (reused on re-runs)
<sorter>_output/       # raw sorter output
analyzer/              # SortingAnalyzer: waveforms, templates, metrics
quality_metrics.csv    # one row per unit
bad_channels.csv       # channels removed during preprocessing
pipeline_run_log.json  # parameters used and unit counts
auto_labels.csv        # UnitRefine predictions (SUA / MUA / noise) — when applicable
phy/                   # Phy export folder — only when export_phy = True
```

Delete `preprocess/` to force reprocessing from scratch. To reopen a saved result in the viewer:

```python
import spikeinterface.full as si, spikeinterface_gui
analyzer = si.load_sorting_analyzer(r'C:\path\to\base_folder\analyzer')
spikeinterface_gui.run_mainwindow(analyzer)
```

---

## Troubleshooting

**All units removed after filtering** — open `quality_metrics.csv` and inspect the values. Common causes:
- Short recording (< 1 min): `presence_ratio` is NaN — skipped automatically, not the issue
- Very noisy data: try loosening `amplitude_cutoff_thresh` (e.g. `0.2`) or `isi_violations_ratio_thresh` (e.g. `2.0`)

**Sorter not found** — check `si.get_installed_sorters()`.

**Dummy probe used** — the PROBE SETUP cell reports a dummy probe when no geometry was found. Set `manual_probe_file` and re-run from the LOAD cell.

**WinError 32 (file locked)** — a sorter process from a previous run is still holding the output files. End leftover `python.exe` processes in Task Manager, then re-run the sorting cell.
