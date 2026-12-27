# Third-party notices

This repository is an independent portfolio project. It is not affiliated with, endorsed by, or maintained by the PyTorch project, Alibaba Cloud, or the Sentence-Transformers authors.

The repository does not vendor model weights or the PyTorch tutorial PDFs. Users download the models from Hugging Face at runtime and obtain the documents themselves, as described in `data/README.md`.

## PyTorch tutorials

The knowledge base is three beginner tutorials published by the PyTorch project.

- Documentation: [Build the Neural Network](https://docs.pytorch.org/tutorials/beginner/basics/buildmodel_tutorial.html), [Datasets & DataLoaders](https://docs.pytorch.org/tutorials/beginner/basics/data_tutorial.html), [Optimizing Model Parameters](https://docs.pytorch.org/tutorials/beginner/basics/optimization_tutorial.html)
- Source repository: [pytorch/tutorials](https://github.com/pytorch/tutorials)
- License file consulted while preparing this repository: [LICENSE on the main branch](https://github.com/pytorch/tutorials/blob/main/LICENSE)

That license file is the BSD 3-Clause License. The copyright line in the file at the time it was consulted reads:

> Copyright (c) 2017-2022, Pytorch contributors

Redistribution and use in source and binary forms, with or without modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the copyright notice, the license conditions, and the disclaimer.
2. Redistributions in binary form must reproduce the copyright notice, the license conditions, and the disclaimer in the documentation and/or other materials provided with the distribution.
3. Neither the name of the copyright holder nor the names of its contributors may be used to endorse or promote products derived from this software without specific prior written permission.

The software is provided "AS IS", without warranties of merchantability or fitness for a particular purpose. The full disclaimer is in the PyTorch tutorials `LICENSE` file linked above.

The BSD license does not grant rights in the PyTorch name or logo. Do not present this project as an official PyTorch product.

The browser PDF printouts in the original working folder are not redistributed here. They omit the license text and include rendered site chrome.

## Qwen2.5-3B-Instruct

The generator is `Qwen/Qwen2.5-3B-Instruct`.

- Model card: https://huggingface.co/Qwen/Qwen2.5-3B-Instruct
- License file: https://huggingface.co/Qwen/Qwen2.5-3B-Instruct/blob/main/LICENSE

When this repository was prepared, the model card identified the license as `qwen-research` (`license: other`). The license text is the Qwen Research License Agreement, copyright Alibaba Cloud. It grants use, reproduction, distribution, and modification for non-commercial purposes. Commercial use requires a separate license from Alibaba Cloud. Redistribution of the Qwen materials has further notice and attribution conditions, including a required notice that Qwen is licensed under the Qwen Research License Agreement.

This repository does not include Qwen weights, tokenizer files, or a copy of that agreement. A public demo that serves the model can itself be a distribution of the materials, and the non-commercial limit still applies. Read the current license file before publishing a demo or using the model for anything other than personal research and evaluation. License labels on this model have changed over time.

The model card also states that `transformers` older than 4.37.0 does not recognize the `qwen2` architecture. That requirement comes from the model card. It was not re-tested in this repository.

## all-MiniLM-L6-v2

The embedding model is `sentence-transformers/all-MiniLM-L6-v2`.

- Model card: https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2

When this repository was prepared, the model card declared `license: apache-2.0`. Weights are downloaded at runtime and are not included here. The model card documents a 384-dimensional sentence embedding and truncation of inputs longer than 256 word pieces.

## Other dependencies

`torch`, `transformers`, `accelerate`, `faiss-cpu`, `pypdf`, `numpy`, and `gradio` are installed from PyPI. This repository does not vendor them. Each package remains under the license shipped by its own project.
