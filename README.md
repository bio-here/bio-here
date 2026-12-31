<picture>
  <source media="(prefers-color-scheme: dark)" srcset="brand/wordmark-inverse.svg">
  <img src="brand/wordmark.svg" width="268" alt="Bio-Here">
</picture>

# Bioinformatics, right here.

Bio-Here builds open-source tools for researchers who work with local files and developers who use Rust. Both projects offer a command-line interface and a library.

[Documentation](https://bio-here.github.io/document) · [中文文档](https://bio-here.github.io/zh/document) · [Project index](https://bio-here.github.io/project)

## Choose a project

| | Project | Use it for | Resources |
| --- | --- | --- | --- |
| <img src="brand/placecare-avatar.svg" width="40" alt=""> | [**placecare**](https://github.com/bio-here/placecare) | Look up plant regulatory element records in an offline copy of PLACE. | [Guide](https://bio-here.github.io/project/placecare) · [v2.0.0](https://github.com/bio-here/placecare/releases/tag/v2.0.0) · [crates.io](https://crates.io/crates/placecare/2.0.0) · [API](https://docs.rs/placecare/2.0.0/placecare/) |
| <img src="brand/seq-here-avatar.svg" width="40" alt=""> | [**seq-here**](https://github.com/bio-here/seq-here) | Work with local sequence files, combine files or integrate file operations into a Rust project. | [Guide](https://bio-here.github.io/project/seq-here) · [v0.2.0](https://github.com/bio-here/seq-here/releases/tag/v0.2.0) · [crates.io](https://crates.io/crates/seq-here/0.2.0) · [API](https://docs.rs/seq-here/0.2.0/seq_here/) |

## Maintenance and releases

`placecare` is our primary project. We maintain `seq-here` as a standalone CLI and a shared file library, adding interfaces as projects need them. Current work focuses on data provenance, file integrity and clear diagnostics.

The guides cover `placecare 2.0.0` and `seq-here 0.2.0`. If you upgrade, check the release notes for changes to report formats and file handling. Cite the software version and the source of any bundled data. The [PLACE data terms](https://dbarchive.biosciencedbc.jp/en/place/lic.html) are separate from the software licenses.

## Get involved

Report issues in [placecare](https://github.com/bio-here/placecare/issues) or [seq-here](https://github.com/bio-here/seq-here/issues). Include your operating system, version, expected result and a minimal example. Use made-up text in place of private data whenever possible.

[Website source](https://github.com/bio-here/bio-here.github.io) · [Brand assets](brand/README.md)
