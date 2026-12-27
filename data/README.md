# Knowledge-base documents

This folder is where the notebook looks for its PDF corpus. The PDFs are not included in the repository.

The original project stored three browser printouts of rendered PyTorch tutorial pages. Those printouts contain site navigation, badges, and logos, and they do not carry the BSD license notice, conditions, and disclaimer. Their redistribution rights were therefore not treated as verified. Copy those printouts into this folder only for a local run, and do not commit them. `data/*.pdf` is listed in `.gitignore`.

## Expected filenames

Place these three files directly in `data/`:

| Filename | Official tutorial |
|---|---|
| `pytorch_build_neural_network.pdf` | [Build the Neural Network](https://docs.pytorch.org/tutorials/beginner/basics/buildmodel_tutorial.html) |
| `pytorch_datasets_dataloaders.pdf` | [Datasets & DataLoaders](https://docs.pytorch.org/tutorials/beginner/basics/data_tutorial.html) |
| `pytorch_optimization.pdf` | [Optimizing Model Parameters](https://docs.pytorch.org/tutorials/beginner/basics/optimization_tutorial.html) |

The notebook reads those filenames only. A file with a different name is ignored.

## How to obtain them

1. Open each tutorial page above.
2. Use the browser’s print dialog and choose **Save as PDF**.
3. Save the file in this directory under the filename in the table.

The same tutorials are maintained as source files in the PyTorch tutorials repository, under the BSD 3-Clause License:

- [buildmodel_tutorial.py](https://github.com/pytorch/tutorials/blob/main/beginner_source/basics/buildmodel_tutorial.py)
- [data_tutorial.py](https://github.com/pytorch/tutorials/blob/main/beginner_source/basics/data_tutorial.py)
- [optimization_tutorial.py](https://github.com/pytorch/tutorials/blob/main/beginner_source/basics/optimization_tutorial.py)
- [LICENSE](https://github.com/pytorch/tutorials/blob/main/LICENSE)

The notebook ingests PDFs with `pypdf`. It does not read the `.py` sources directly. If you redistribute tutorial text, keep the PyTorch copyright notice, license conditions, and disclaimer with that text. See `docs/THIRD_PARTY_NOTICES.md`.

A PDF saved from the HTML documentation also captures the page header and navigation. That text is chunked and embedded with the tutorial body, and it can affect which passages are retrieved. A clean export, with the site chrome left out, produces a better knowledge base.

## What a successful local corpus looks like

After the three files are in place, the ingestion cell prints a page count for each PDF, then a chunk count. In the original Colab session the three printouts produced 49 chunks of 800 characters with 150 characters of overlap. A PDF saved from a later revision of the same page can produce a different page count and a different chunk count. That difference is expected.
