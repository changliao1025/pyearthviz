# PyEarthViz

<p align="center">
  <img src="https://raw.githubusercontent.com/changliao1025/pyearthviz/main/docs/source/_static/logo.png" alt="PyEarthViz Logo" width="240">
</p>

[![DOI](https://zenodo.org/badge/1137223209.svg)](https://doi.org/10.5281/zenodo.18797442)
[![License](https://img.shields.io/badge/license-BSD%203--Clause-blue.svg)](https://github.com/changliao1025/pyearthviz/blob/main/LICENSE)
[![PyPI version](https://badge.fury.io/py/pyearthviz.svg)](https://badge.fury.io/py/pyearthviz)
[![PyPI Downloads](https://static.pepy.tech/badge/pyearthviz)](https://pepy.tech/project/pyearthviz)
[![Conda Version](https://img.shields.io/conda/v/conda-forge/pyearthviz.svg)](https://anaconda.org/conda-forge/pyearthviz)
[![Conda Downloads](https://anaconda.org/conda-forge/pyearthviz/badges/downloads.svg)](https://anaconda.org/conda-forge/pyearthviz)
[![Documentation](https://readthedocs.org/projects/pyearthviz/badge/?version=latest)](https://pyearthviz.readthedocs.io)

> A lightweight Python package for publication-quality 2D visualization and plotting of geospatial and Earth science data.

## Overview

PyEarthViz is designed to be lightweight, versatile, and reliable for creating publication-quality 2D visualizations of geospatial and scientific data. Built on top of `matplotlib` and `cartopy`, it provides specialized tools for geographic mapping, time series analysis, statistical plots, ridge/ladder plots, animations, and color schemes.

If you find this package useful, please cite it in your work. You can also support development by [buying me a coffee](https://www.buymeacoffee.com/changliao) or sponsoring on [GitHub](https://github.com/sponsors/changliao1025).

**PyEarthSuite Ecosystem:**
PyEarthViz is part of the modular **PyEarthSuite** ecosystem, allowing you to install only what you need while using all packages together:

- **[pyearth](https://github.com/changliao1025/pyearth)** - Core GIS operations, spatial toolbox, and system utilities
- **[pyearthviz](https://github.com/changliao1025/pyearthviz)** (this package) - 2D visualization utilities
- **[pyearthviz3d](https://github.com/changliao1025/pyearthviz3d)** - 3D visualization with GeoVista
- **[pyearthriver](https://github.com/changliao1025/pyearthriver)** - River network graph algorithms and data structures
- **[pyearthmesh](https://github.com/changliao1025/pyearthmesh)** - Mesh generation and manipulation tools
- **[pyearthbuffer](https://github.com/changliao1025/pyearthbuffer)** - Spatial buffering utilities
- **[pyearthhelp](https://github.com/changliao1025/pyearthhelp)** - Helper utilities for data access (NWIS, NLDI, GSIM) and HPC operations

## Installation

### Conda / Pip (Recommended)

`PyEarthViz` depends on `gdal` and `cartopy`, which are easiest to install via `conda`:

```bash
# Install from conda-forge (recommended)
conda install -c conda-forge pyearthviz

# Or install from pip (requires GDAL and Cartopy pre-installed)
pip install pyearthviz
```

### Dependencies

**Required:**
- `numpy` - numerical computing
- `matplotlib` - 2D plotting library
- `cartopy` - geospatial data processing and mapping
- `gdal` - geospatial data abstraction library
- `pandas` - data manipulation and analysis
- `scipy` - scientific computing
- `statsmodels` - statistical modeling
- `pyearth` - core GIS operations and spatial utilities

### Building from Source

```bash
git clone https://github.com/changliao1025/pyearthviz.git
cd pyearthviz

conda install -c conda-forge numpy matplotlib cartopy gdal pandas scipy statsmodels pyearth
pip install -e .
```

## Quick Start

```python
import pyearthviz
```

See the [documentation](https://pyearthviz.readthedocs.io) for plotting examples and API usage.

## Key Features

- **Map (`map`):** Raster/vector mapping, multi-layer maps, study area visualization, animations, and zebra coordinate frames
- **Time Series (`timeseries`):** Single/multi-variable plots, monthly aggregations, dual y-axis plots, variation/confidence intervals, 3D time series, and inset zoom
- **Scatter (`scatter`):** Standard/multi-dataset scatter plots, density scatter, and LOWESS smoothing
- **Histogram (`histogram`):** Standard histograms, CDF plots, combined histogram + CDF, and multi-distribution comparisons
- **Box Plot (`boxplot`), Bar Plot (`barplot`), Ridge Plot (`ridge`), & Ladder Plot (`ladder`):** Statistical distribution and categorical comparisons with reference lines
- **Animation & Color (`animation`, `color`):** Polygon animations, diverging/qualitative colormaps, and N-color palettes
- **Utilities:** Optimal tick spacing, line styles, custom axis formatters, and general XY plotting

## Documentation

Full documentation, API reference, and tutorials are available at [https://pyearthviz.readthedocs.io](https://pyearthviz.readthedocs.io).

## Citation

If you use `PyEarthViz` in your work, please cite:

- Chang Liao. (2026). PyEarthViz: A lightweight Python package for 2D visualization of Earth science data. (Software). Zenodo. https://doi.org/10.5281/zenodo.18797442

## Acknowledgments

This research was supported as part of the Next Generation Ecosystem Experiments-Tropics, funded by the U.S. Department of Energy, Office of Science, Office of Biological and Environmental Research at Pacific Northwest National Laboratory. The study was also partly supported by U.S. Department of Energy Office of Science Biological and Environmental Research through the Earth and Environmental System Modeling program as part of the Energy Exascale Earth System Model (E3SM) project.

A portion of this research was performed using `Earth System Numerical Simulation Facility` Research Computing at Institute of Atmospheric Physics, Chinese Academy of Sciences.

## License & Disclaimer

Copyright © 2022, Battelle Memorial Institute.
Copyright © 2026, Institute of Atmospheric Physics, Chinese Academy of Sciences (IAP).
Licensed under the **BSD 3-Clause License** — see [LICENSE](https://github.com/changliao1025/pyearthviz/blob/main/LICENSE) for the full terms and conditions. For the 2022 DOE/PNNL-sponsored work, see also [disclaimer.md](https://github.com/changliao1025/pyearthviz/blob/main/disclaimer.md).

**Disclaimer:**
THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDERS OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
