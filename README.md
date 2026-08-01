# DeepBump 256 — ncnn build
###### v0.1

The DeepBump normal-map model, converted from ONNX to [ncnn](https://github.com/Tencent/ncnn)
format so it can be loaded by ncnn-based tools.

This repository holds **only the model**. It is not a program, and it is not the DeepBump
project — see [Origin](#origin) below for that.

## Disclaimer — made with Claude

This conversion, and this README, were produced with the help of [Claude](https://claude.ai)
(Anthropic), working in Claude Code.

## Files

| File | What it is |
| --- | --- |
| `deepbump256.ncnn.param` | The network layout in plain text — 97 layers, 111 blobs. |
| `deepbump256.ncnn.bin` | The weights. |

Input `in0` is one channel at 256x256 — a greyscale height or brightness image, values 0 to 1.
Output `out0` is three channels at 256x256 — a tangent-space normal map, already through a
sigmoid, so values are 0 to 1 and want the usual `v * 2 - 1` to become a direction.

The 256x256 size is fixed and cannot be changed at load time; the conversion traced the model
at that shape. Larger images need tiling.

## Origin

The model comes from **DeepBump** by HugoTini:

<https://github.com/HugoTini/DeepBump>

Copyright (C) HugoTini. Licensed under GPL-3.0.

## Modification

**This is a modified form of the original work.** On 1 August 2026, `deepbump256.onnx` from
the upstream project was converted to ncnn format with [pnnx](https://github.com/pnnx/pnnx):

```
pip install pnnx
pnnx deepbump256.onnx inputshape=[1,1,256,256]
```

No weights were retrained, pruned or quantised. The conversion rewrites the same network into
ncnn's own file format and fuses some activations into the convolutions ahead of them, which is
a normal part of what pnnx does.

## Corresponding source

The preferred form for modifying this model is the original `deepbump256.onnx`, available from
the upstream project linked above. The command that produced the files here is written out in
full in the section above, so the conversion can be repeated from that original.

## Using it

Point any ncnn-based tool at this folder.

## License

GPL-3.0, inherited from the upstream project. Full text in [`LICENSE`](LICENSE).

This is a redistribution, not a relicensing. The copyright is HugoTini's; the GPL requires that
the same terms travel with any copy, including a converted one.
