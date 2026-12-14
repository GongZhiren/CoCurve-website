# CoCurve: Cross-Module Co-Pruning Curvature for Structured LLM Pruning

[Project page](https://gongzhiren.github.io/CoCurve-website/) · [Paper](https://arxiv.org/abs/2607.17568) · [Code](https://github.com/GongZhiren/CoCurve) · [Tutorial](https://gongzhiren.github.io/CoCurve-website/tutorial.html)

CoCurve estimates how pairs of components interact when pruned together. Its Fisher matrix captures cross-module interactions using a Gram product of single-unit ablations.

## Local preview

From the repository root, run `python3 -m http.server --bind 127.0.0.1 8000` and open [the preview](http://127.0.0.1:8000/).
