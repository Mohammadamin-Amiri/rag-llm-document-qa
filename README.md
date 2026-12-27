# RAG document question answering

Independent portfolio project: a local retrieval-augmented generation notebook that answers questions from three PyTorch beginner tutorials.

The notebook extracts text from PDFs, splits it into overlapping character windows, embeds those windows, retrieves the three nearest windows, and asks a local instruction model to answer from that context only. Retrieved answers include the source filename.

This is not a production system. It has no deployment, no authentication, and no claim of real-world users. The cleaned notebook in this folder has not been executed end to end. The original Colab session that this pipeline was taken from did produce answers on 8 September 2026. Those outputs were left in the original notebook and are not copied here.

## Architecture

```text
PDF files in data/
        |
        v
pypdf text extraction
        |
        v
800-character chunks, 150-character overlap
        |
        v
sentence-transformers/all-MiniLM-L6-v2  (384-d)
        |
        v
FAISS IndexFlatL2, top 3
        |
        v
Qwen/Qwen2.5-3B-Instruct
chat prompt, greedy decoding (do_sample=False, max_new_tokens=220)
        |
        v
answer plus unique source filenames
        |
        v
Gradio text interface (share=False)
```

Nothing in that path uses a hosted generation API. Both models are loaded with Hugging Face libraries. The language model is loaded once.

The prompt tells the model to use only the retrieved context, to say when the context is insufficient, and to keep the answer concise. Chunks from the three PDFs share one FAISS index. Each chunk records the PDF filename, and the answer lists the unique filenames among the top 3 hits.

## Repository layout

```text
rag-llm-document-qa/
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   └── rag_document_qa.ipynb
├── data/
│   └── README.md
└── docs/
    └── THIRD_PARTY_NOTICES.md
```

## Hardware

The original session ran on a Colab T4 GPU and loaded `Qwen/Qwen2.5-3B-Instruct` in float16 with `device_map="auto"`.

| Environment | Behavior in this notebook |
|---|---|
| NVIDIA GPU | float16 weights and `device_map="auto"`, matching the original session |
| CPU | float32 weights and `device_map="auto"` |

Float32 on CPU is a portability branch. The original notebook always requested float16 because it ran on a T4. Float16 CPU inference is not the documented path here. CPU execution of a 3B model is slow and uses more RAM than the float16 GPU path. Memory use was not measured in this repository.

The Qwen2.5-3B-Instruct model card lists 3.09 billion parameters. Float16 weights are on the order of 6 GB before activations, the tokenizer, and the embedding model. That is an estimate from the published parameter count, not a measurement from this project. A T4-class GPU is a reasonable starting point because that is what the original session used. A smaller GPU may run out of memory.

The first embedding-model cell and the language-model cell download weights from Hugging Face. Those downloads were not run while preparing this folder.

## Dependency versions

`requirements.txt` lists the original runtime libraries and the notebook package for launching Jupyter locally. It does not pin versions. The Colab notebook contained no `pip freeze`, and inventing pins would pretend this tree had been tested.

What is actually known:

| Item | Evidence |
|---|---|
| Python 3.13 on Colab | A Hugging Face warning path in the original notebook was `/usr/local/lib/python3.13/dist-packages`. The patch version was not recorded. |
| `torch`, `transformers`, `accelerate`, `sentence-transformers`, `faiss-cpu`, `pypdf`, `gradio`, `numpy` | Imported or installed by the original notebook. No version numbers were printed. |
| `transformers` and Qwen2 | The model card says releases older than 4.37.0 raise `KeyError: 'qwen2'`. That statement was not re-tested here. |
| PyTorch Tutorials `2.14.0+cu130` | Footer text inside the original PDF printouts. It identifies the documentation build, not the installed `torch` wheel. |
| Jupyter widget metadata `1.2.0` and `1.5.0` | Stored in the original notebook outputs. These are widget view versions, not pins for the RAG libraries. |
| `torch_dtype` deprecation | The original model-load cell warned that `torch_dtype` is deprecated in favor of `dtype`. The call was kept so the load matches the session that completed. |

## Installation

From the repository root, run the commands for your shell. Both options install Jupyter Notebook and the runtime dependencies.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

A GPU build of PyTorch may require the wheel index documented by the PyTorch project for your CUDA version. The default `pip install torch` wheel is not guaranteed to match the Colab T4 environment. This repository was not used to install or import these packages.

## Documents

The PDFs are intentionally absent. `data/README.md` names the three official tutorial pages, the filenames the notebook expects, and how to save them locally. `docs/THIRD_PARTY_NOTICES.md` records the BSD 3-Clause terms for the tutorials and the Qwen Research License.

The notebook stops with a clear error before any model download if `data/` does not contain:

- `pytorch_build_neural_network.pdf`
- `pytorch_datasets_dataloaders.pdf`
- `pytorch_optimization.pdf`

## Usage

With the virtual environment active, launch Jupyter from the repository root. The notebook locates the repository by walking upward until it finds `requirements.txt` and `data/README.md`.

```bash
jupyter notebook notebooks/rag_document_qa.ipynb
```

Run the cells from top to bottom. One cell checks the 800/150 splitter on a synthetic string. Later cells ingest the PDFs, build the index, load Qwen once, answer one example question, and open Gradio.

Example question, the same one used in the original multi-document cells:

```text
What is the purpose of an optimizer during neural network training?
```

The Gradio cell calls `demo.launch(share=False)`. It serves the UI on the local machine and does not create a public `gradio.live` tunnel. The original Colab runtime enabled sharing on its own. That behavior is not kept.

An optional `HF_TOKEN` environment variable can raise Hugging Face rate limits. The original session downloaded the public models without a token and recorded a warning about unauthenticated requests. No token is stored in this repository.

## License

No license has been selected yet for this portfolio notebook. Add one before publishing the repository if you want others to reuse the code.

Third-party terms still apply. Qwen2.5-3B-Instruct was published under the Qwen Research License (non-commercial unless Alibaba Cloud grants a separate license) at the time this folder was prepared. The embedding model card declared Apache-2.0. The tutorials are BSD 3-Clause. Details and links are in `docs/THIRD_PARTY_NOTICES.md`.

## Limitations

- Retrieval is exact L2 search over a few dozen chunks. There is no reranker, no BM25 index, and no persistent index.
- Chunks are raw character windows. They split sentences and code, and they keep whatever text `pypdf` extracts, including tutorial-site navigation if that navigation was part of the PDF.
- `all-MiniLM-L6-v2` truncates inputs longer than 256 word pieces. An 800-character chunk is usually shorter than that limit, but a chunk full of symbols or markup can still be truncated.
- Generation is greedy and single-turn. The notebook does not measure answer quality, and it does not check that the model stayed inside the retrieved context.
- Model revisions are not pinned. A later Hugging Face upload of the same model id can change the answer.
- Package versions are not pinned, for the reason in the versions section above.
- The Gradio layer is a local demo. It is not a service, and sharing is off.

## Possible later work

- Pin `requirements.txt` after a clean run that records `pip freeze`.
- Pin Hugging Face model revisions.
- Build chunks from the BSD-licensed tutorial source files so the index is not contaminated by website chrome.
- Save the FAISS index between sessions.
- Add a small question set that checks the cited filename.
- Switch the loader from `torch_dtype` to `dtype` once a current `transformers` release is verified.
