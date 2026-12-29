<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/brand/orbit-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/brand/orbit-light.png">
    <img src="assets/brand/orbit-light.png" width="280" alt="scoop-bucket logo">
  </picture>
</p>

# NC Scoop Bucket

Official [Scoop](https://scoop.sh) bucket for **[NC (Nomancry)](https://github.com/nomancry-inprod/nomancry)** on Windows.

## Install

```powershell
scoop bucket add nomancry-inprod https://github.com/nomancry-inprod/scoop-bucket
scoop install nc
nc --version
```

## Upgrade

```powershell
scoop update nc
```

## Contributing

See [`AGENTS.md`](AGENTS.md) for manifest validation, `MAJOR.FEATURE.HOTFIX` versioning, and Pull Request guidelines.
