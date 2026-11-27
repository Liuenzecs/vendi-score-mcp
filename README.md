# Vendi Score MCP — Verified CPU Tools

**English** | [简体中文](README_zh.md)

[![Release](https://img.shields.io/github/v/release/Liuenzecs/vendi-score-mcp)](https://github.com/Liuenzecs/vendi-score-mcp/releases/latest)
[![Python 3.11](https://img.shields.io/badge/Python-3.11-blue.svg)](https://www.python.org/)
[![Runtime: CPU-Only](https://img.shields.io/badge/Runtime-CPU--Only-lightgrey.svg)](#scope-and-known-limits)
[![MCP](https://img.shields.io/badge/Protocol-MCP-informational.svg)](https://modelcontextprotocol.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

A tested, CPU-only **Model Context Protocol (MCP)** adapter for the official **Vendi Score** implementation. Two tools compute diversity directly from a supplied similarity kernel or supplied numeric vectors—requiring no local models, GPU, embedding generation, or API credentials.

- **Paper**: [Cousins Of The Vendi Score: A Family Of Similarity-Based Diversity Metrics For Science And Machine Learning](https://proceedings.mlr.press/v238/pasarkar24a.html), AISTATS 2024. *(This repository is a newly validated engineering example, not a claim of publication in 2026.)*
- **Official code**: [vertaix/Vendi-Score](https://github.com/vertaix/Vendi-Score), pinned to commit `ff1dfdbe6356b98a6087540f215b9a9db6db7c11`.

## Verification Pipeline

```mermaid
flowchart LR
    Up["Pinned Official Code\n(vertaix/Vendi-Score)"] --> Native["Native Reference Runs\n(reference.json)"]
    Up --> Adapter["Typed Thin MCP Adapter\n(Unmodified Math Core)"]
    Adapter --> Stdio["Real Stdio MCP Calls\n& Clean ZIP Acceptance"]
    Native --> Diff["Zero-Deviation Audit\n(max |diff| = 0, 81 tests)"]
    Stdio --> Diff
    Diff --> Prov["Provenance Artifacts\n(reports/*.json)"]
```

## Install and Connect

Tested on **Windows x64 / Python 3.11**. Download `Vendi-Score-mcp.zip` from [Releases](https://github.com/Liuenzecs/vendi-score-mcp/releases), extract it, and follow [USAGE.md](USAGE.md). Initial dependency installation requires internet access; computation runs completely offline with no API keys.

To run from a source checkout, open PowerShell in the repository root and substitute your Python 3.11 path:

```powershell
$Python311 = "C:\Python311\python.exe"
& $Python311 -m venv .venv
.\.venv\Scripts\python.exe -m pip install --use-feature=truststore -r src\requirements.txt
.\.venv\Scripts\python.exe -m pip check
.\.venv\Scripts\python.exe src\Vendi-Score_mcp.py
```

The final command starts a stdio MCP server for any compatible client. Client configuration and complete parameter schemas are documented in [USAGE.md](USAGE.md).

## Tools and Verified Results

| Tool | Unmodified Scientific Function | Input |
| --- | --- | --- |
| `vendi_score_similarity` | `vendi.score_K` | Finite symmetric positive-semidefinite kernel `K`; optional `q`, `p`, `normalize` |
| `vendi_score_embeddings` | `vendi.score_dual` | Pre-supplied numeric vectors `X`; optional `q`, `normalize` |

Example arguments: `{"X": [[1,0],[1,0],[0,1]], "q": 1}` *(explicitly synthetic numeric vectors, not model-generated embeddings)*.

| Test Case | Original Function | Actual MCP Call |
| --- | ---: | ---: |
| Official README kernel, `q=1` | `2.1573004833739833` | `2.1573004833739833` |
| Official README kernel, `q=2` | `1.9480519480519483` | `1.9480519480519483` |
| Supplied duplicated vectors, `q=1` | `1.8898815748423097` | `1.8898815748423097` |
| Supplied duplicated vectors, `q=2` | `1.7999999999999998` | `1.7999999999999998` |
| Three orthogonal samples, `q=1` | `2.9999999999999996` | `2.9999999999999996` |
| Three identical samples, `q=1` | `1.0000000000000013` | `1.0000000000000013` |

Each successful call persists its complete inputs, native scalar output, source provenance, and original warnings into a unique result file and returns that file's absolute path.

## Verification and Reproducibility

- **81 independent tests** passed; development real stdio checks covered **33 successful calls** and **38 expected errors**.
- Source checkout, independent clean environment, and independently extracted final ZIP each passed **18 formal MCP acceptance cases**.
- The extracted ZIP additionally passed **13 scientific comparisons** and **5 expected errors** with **maximum difference = 0** against the original functions.
- The [Paper2Agent](https://github.com/Liuenzecs/paper2agent-workbench) CLI also executed **7 successful real MCP calls** and **1 expected error**.
- Full archived evidence is included: [saved native references](notebooks/vendi_reference/reference.json), [independent verification](reports/verification-vendi_metrics.json), [ZIP delivery validation](reports/delivery-validation.json), and [CLI evidence](reports/product-cli-validation.json).

Public report copies redact workstation path strings only; numeric payloads, errors, and scientific results are preserved verbatim. [Publication provenance](reports/publication-provenance.json) records both original and public-copy hashes. Paths in archived reports are provenance metadata; fresh runs write actual local paths.

The archived `manifest.json` records implementation handoff status. Final acceptance is established by the later verification and delivery reports linked above.

Run the independent verification suite locally:

```powershell
.\.venv\Scripts\python.exe -m pip install --use-feature=truststore -r requirements-dev.txt
$env:VENDI_VERIFICATION_OUTPUT = Join-Path (Get-Location) "tests\results\local-run"
.\.venv\Scripts\python.exe -X utf8 -m pytest tests\code\vendi_metrics\test_vendi_score_similarity.py tests\code\vendi_metrics\test_vendi_score_embeddings.py -q
New-Item -ItemType Directory -Force tests\logs | Out-Null
.\.venv\Scripts\python.exe -X utf8 tests\code\vendi_metrics\verify_stdio.py
```

The stdio verifier intentionally refuses to overwrite its `tests/results/vendi_metrics/stdio-v1` evidence directory. Preserve or move it before rerunning.

## Scope and Known Limits

- Original functions lacked type annotations, so static automatic conversion refused them. This repository provides a reviewed typed adapter and tests it independently without altering the scientific algorithm.
- `q=0` is explicitly rejected: the pinned original all-ones kernel returns `2` despite having mathematical rank `1`, due to tiny positive eigenvalue roundoff. The original behavior is preserved, and very small positive `q` values can also be numerically sensitive.
- Positive finite `q` and the literal `"inf"` are supported. Invalid shapes, non-finite inputs, invalid probabilities, invalid kernels, and zero vectors are rejected.
- Verification covers these two numerical functions only; it does not reproduce model training, feature extraction, datasets, or full paper benchmarks.
- Model-import blocking and disabled GPU visibility act as scope guards rather than a security sandbox.
- This repository is the focused Vendi Score MCP example produced during the [Paper2Agent](https://github.com/Liuenzecs/paper2agent-workbench) trial; it does not include the full workbench web app or any private paper library.

## Citation

If you use the underlying Vendi Score diversity metrics in academic work, please cite the original AISTATS 2024 paper:

```bibtex
@inproceedings{pasarkar2024cousins,
  title={Cousins Of The Vendi Score: A Family Of Similarity-Based Diversity Metrics For Science And Machine Learning},
  author={Pasarkar, Amey P. and Dieng, Adji Bousso},
  booktitle={Proceedings of the 27th International Conference on Artificial Intelligence and Statistics (AISTATS)},
  volume={238},
  pages={3808--3816},
  year={2024},
  publisher={PMLR}
}
```

## License

MIT for the adapter and documentation ([LICENSE](LICENSE)). Upstream scientific source retains its original MIT notices—see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
