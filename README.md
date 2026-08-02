<h1 align="center">DeepBump ncnn</h1>

<p align="center">
  <img alt="Version 0.1" src="https://img.shields.io/badge/Version-0.1-0072B2?style=for-the-badge">
  <img alt="ncnn format" src="https://img.shields.io/badge/Format-ncnn-E69F00?style=for-the-badge">
  <img alt="256x256 input" src="https://img.shields.io/badge/Input-256%C3%97256-56B4E9?style=for-the-badge">
  <img alt="GPL-3.0 License" src="https://img.shields.io/badge/License-GPL--3.0-009E73?style=for-the-badge">
  <img alt="Built with Claude" src="https://img.shields.io/badge/Built%20with-Claude-CC79A7?style=for-the-badge">
</p>

<p align="center">
  <a href="#what-it-is">What it is</a> &nbsp;•&nbsp;
  <a href="#files">Files</a> &nbsp;•&nbsp;
  <a href="#usage">Usage</a> &nbsp;•&nbsp;
  <a href="#origin">Origin</a> &nbsp;•&nbsp;
  <a href="#modification">Modification</a> &nbsp;•&nbsp;
  <a href="#license">License</a>
</p>

> [!NOTE]
> **Claude was used to produce this conversion.** The conversion and this README were made
> with the help of [Claude](https://claude.ai) (Anthropic), working in Claude Code.

---

## What it is

The DeepBump normal-map model, converted from ONNX to [ncnn](https://github.com/Tencent/ncnn)
format so it can be loaded by ncnn-based tools.

This repository holds **only the model**. It is not a program, and it is not the DeepBump
project — see [Origin](#origin) for that.

---

## Files

| File | What it is |
|:--|:--|
| **`deepbump256.ncnn.param`** | The network layout in plain text — 97 layers, 111 blobs. |
| **`deepbump256.ncnn.bin`** | The weights. |

| Blob | Shape | What it holds |
|:--|:--|:--|
| **`in0`** | 1 × 256 × 256 | A greyscale height or brightness image, values 0 to 1. |
| **`out0`** | 3 × 256 × 256 | A tangent-space normal map, already through a sigmoid, so values are 0 to 1 and want the usual `v * 2 - 1` to become a direction. |

> [!IMPORTANT]
> **The 256×256 size is fixed** and cannot be changed at load time — the conversion traced the
> model at that shape. Larger images need tiling.

---

## Usage

Point any ncnn-based tool at this folder.

---

## Origin

The model comes from **DeepBump** by HugoTini:

<https://github.com/HugoTini/DeepBump>

Copyright (C) HugoTini. Licensed under GPL-3.0.

---

## Modification

**This is a modified form of the original work.** On 1 August 2026, `deepbump256.onnx` from
the upstream project was converted to ncnn format with [pnnx](https://github.com/pnnx/pnnx):

```sh
pip install pnnx
pnnx deepbump256.onnx inputshape=[1,1,256,256]
```

No weights were retrained, pruned or quantized. The conversion rewrites the same network into
ncnn's own file format and fuses some activations into the convolutions ahead of them, which is
a normal part of what pnnx does.

### Corresponding Source

The preferred form for modifying this model is the original `deepbump256.onnx`, available from
the upstream project linked above. The command that produced the files here is written out in
full in the section above, so the conversion can be repeated from that original.

---

## License

GPL-3.0, inherited from the upstream project. Full text in [`LICENSE`](LICENSE).
