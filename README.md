[![Automatic version updates](https://github.com/zopencommunity/samplomaticport/actions/workflows/bump.yml/badge.svg)](https://github.com/ZOSOpenTools/samplomaticport/actions/workflows/bump.yml)

# samplomatic

Sample randomizations of Qiskit quantum circuits (e.g. Pauli twirling and noise injection) using declarative, composable annotations

# Installation and Usage

Use the zopen package manager ([QuickStart Guide](https://zopen.community/#/Guides/QuickStart)) to install:
```bash
zopen install samplomatic
```

# Building from Source

1. Clone the repository:
```bash
git clone https://github.com/zopencommunity/samplomaticport.git
cd samplomaticport
```
2. Build using zopen:
```bash
zopen build -vv
```

See the [zopen porting guide](https://zopen.community/#/Guides/Porting) for more details.

# Documentation


# Troubleshooting

# Contributing
Contributions are welcome! Please follow the [zopen contribution guidelines](https://github.com/zopencommunity/meta/blob/main/CONTRIBUTING.md).

## Building on z/OS

samplomatic is pure Python; it builds with the standard zopen Python
pipeline. Its compiled dependencies (qiskit, rustworkx, orjson) are
cross-compiled z/OS ports — see `patches/README.md`. The check phase runs a
Pauli-twirled Bell circuit through `build()` and `sample()`.
