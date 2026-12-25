# A small model that points at the facts of a business in what its owner writes

It runs inside a web page, on the visitor's graphics card: after the download, reading a text makes no request to any site. It reads English, Spanish, Portuguese, French, German, Hindi and Hinglish, with or without a small table, and writes
lines such as `rent | month | 4,200 a month`: the field, how to read it, and a piece copied from the text. **It never writes a figure**: code reads the number from the copied piece.

It was made for BreakingSet, a stress test for any company, where it fills in part of a form that the person then checks.

## How right it is
A sealed exam of 60 invented businesses by an author who did not see this model, run once by a plan written before it, in Chrome, with the checks of the page after the model:

| | Right [95 %] | Wrong | Not said by the owner | Contradictions noticed |
|---|---|---|---|---|
| Whole form | 513 of 644 · 79.7 % [74.4, 84.6] | 25 of 596 · 4.2 % | 58 of 596 · 9.7 % | 11 of 15 |
| Without the sector, which the page asks | 469 of 584 · 80.3 % [75.0, 85.3] | 10 of 537 · 1.9 % | 58 of 537 · 10.8 % | 11 of 15 |

Total sales were missing or wrong in 13 of the 55 cases that gave them, and about half of the «not said» are the right fact under a name cut in another way. German was the weakest language. **Do not use what it writes without a person looking at it.** The same
checks with a model of 35B get 92.5 % right.

## Files
15 files, 309 MB, version `66f02efa1ad2`. They are compressed with gzip and meant for the page's own loader (`model/src` of the project), which checks each one against its SHA-256; `from_pretrained` does not open them as they are.
`ort.wasm.gz` is ONNX Runtime Web, unchanged. It needs WebGPU with `shader-f16` and about 2 GB of free memory. On the integrated graphics of a laptop (Intel UHD) a text of about 90 words takes some 9 seconds.

## How it was made
- Base: [Qwen/Qwen3-0.6B](https://huggingface.co/Qwen/Qwen3-0.6B). LoRA merged into the weights, 4 bits in blocks of 32, and without the tokens of scripts that it does not read (Chinese, Cyrillic, Arabic and others): for those it is worse than the base.
- Graph for the browser: [onnx-community/Qwen3-0.6B-ONNX-OPT](https://huggingface.co/onnx-community/Qwen3-0.6B-ONNX-OPT), with these weights.
- Data: 6,923 examples about invented companies. A program draws every figure; the sentences around them were written by code, by hand, by Gemma 4 E4B and by Qwen4 35B; a program checks that each quote is in the text and carries the drawn number.
- No real company, person or client is in the data.

## Not for
Financial advice, rating companies, or filling in anything that nobody will check.

## Licences
The model: Apache 2.0 (`LICENSE.txt`), with the changes in `NOTICE.txt`. ONNX Runtime Web: MIT, Microsoft Corporation (`LICENSE-onnxruntime.txt`).

## What this repository is
The files that the page downloads when somebody asks it to read their words on their own computer. They are in a repository of their own because of their size. The code, the exam and the way they were made are in the repository of the page.
GitHub Pages serves them at `/breakingset-reader/`, beside the page, which is at `/breakingset/` of the same site. A new version of the model changes all the hashes: the page and these files have to be published together.
