# IGRF14

The Gauss coefficients for the International Geomagnetic Reference Field 14th
generation. The coefficients are stored originally in a custom format ASCII
file. Here, we'll download it and reformat it to a netCDF file, which is easier
to load and smaller to distribute due to compression.

![Four panels with red, blue, and white figures showing mostly white (0) for g, h, and their secular variations](preview.jpg)

| | Summary |
|--:|:--|
| File | `igrf14.nc` |
| Size | 0.036 Mb |
| Version | [v1](https://github.com/fatiando-data/igrf14/releases/latest) |
| License | [CC-BY](https://creativecommons.org/licenses/by/4.0/) |
| MD5 | `md5:de432459b317008e2e51b617ebb51c26` |
| SHA256 | `sha256:8b9538e9f85131329651318495f605488c374b1fb79d74cb0e55dd7ad6974eac` |
| Source | International Association of Geomagnetism and Aeronomy. (2024). IGRF-14. Zenodo. doi:[10.5281/zenodo.14218973](https://doi.org/10.5281/zenodo.14218973).
 |
| Original license | CC-BY |
| Processing code | [`prepare.ipynb`](https://nbviewer.org/github/fatiando-data/igrf14/blob/main/prepare.ipynb) |

## Changes made

> These are the changes made to the original dataset.

Reformat as a netCDF file with the 2 separate coefficients and their secular
variations. Coefficients are 3D arrays with the epoch, degree, and order as
dimensions. Secular variation are 2D arrays with degree and order as dimensions.
Values where degree = 0 or degree < order are set to NaN. Metadata was added to
the netCDF file and all data and coordinate variables.

## About this repository

This is a place to format and prepare the original dataset for use in our
software, tutorials, and documentation.

We include the source code that prepares the datasets for redistribution by
filtering, standardizing, converting coordinates, compressing, etc.
The goal is to make loading the data as easy as possible (e.g., a single call
to `pandas.read_csv` or `xarray.load_dataset`).
Whenever possible, the code also downloads the original data (otherwise the
original data are included in this repository).

> 💡 **Tip:** The easiest way to download this dataset is using
> [Pooch](https://www.fatiando.org/pooch), particularly to download straight
> from the DOI of a release.

## Contributing

See our [Contributing Guidelines][contrib] for information on proposing new
datasets and making changes to this repository.

## License

All Python source code is made available under the BSD 3-clause license. You
can freely use and modify the code, without warranty, so long as you provide
attribution to the authors.

Unless otherwise specified, all data files and figures created by the code are
available under the Creative Commons Attribution 4.0 License (CC-BY).

See [`LICENSE.txt`](LICENSE.txt) for the full text of each license.

The license for the original data is specified in this `README.md` file.


[contrib]: https://github.com/fatiando-data/.github/blob/main/CONTRIBUTING.md
