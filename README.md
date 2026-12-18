<!--[![Notebooks Deployment Status](https://github.com/chizkidd/Karpathy-Neural-Networks-Zero-to-Hero/actions/workflows/deploy-notebooks.yml/badge.svg)](https://github.com/chizkidd/Karpathy-Neural-Networks-Zero-to-Hero/actions/workflows/deploy-notebooks.yml)-->
[![View Notebooks](https://img.shields.io/badge/View-Live%20Notebooks-blue?logo=github)](https://chizkidd.github.io/Karpathy-Neural-Networks-Zero-to-Hero/)
![visitor badge](https://visitor-badge.laobi.icu/badge?page_id=chizkidd.Karpathy-Neural-Networks-Zero-to-Hero)
[![Ask DeepWiki](https://deepwiki.com/badge.svg)](https://deepwiki.com/chizkidd/Karpathy-Neural-Networks-Zero-to-Hero)

<!--
> **Note:** Specialized deep-dive into neural networks here. For other topics, see the list below:
> - RNNs/CNNs/sequence models: [deep-learning-models](https://github.com/chizkidd/deep-learning-models)
> - Attention-based models (eg. transformers, GPT): [transformers-from-scratch](https://github.com/chizkidd/transformers-from-scratch)
> - Micheal Nielsen Neural Networks & Deep Learning: [Course](https://github.com/chizkidd/mnielsen-neural-networks-and-deep-learning)
> - Fast.ai Practical Deep Learning for Coders: [Course](https://github.com/chizkidd/fastai)
> - Computer Vision: [EECS498-Deep-Learning-for-Computer-Vision](https://github.com/chizkidd/EECS498-Deep-Learning-for-Computer-Vision)
> - Reinforcement Learning (Sutton & Barto) Notes: [Github](https://github.com/chizkidd/rl-sutton-barto-notes), [PDF](https://chizkidd.github.io/rl-sutton-barto-notes/rl-notes.pdf), [HTML](https://chizkidd.github.io/rl-sutton-barto-notes/)
> - Deep Reinforcement Learning: [Huggingface-deep-RL-course](https://github.com/chizkidd/huggingface-deep-RL-course)
> - Inference Engineering: [mini-vllm](https://github.com/chizkidd/mini-vllm)
-->


# Neural Networks: Zero to Hero

This repository contains my detailed implementations of Andrej Karpathy's [Neural Networks: Zero to Hero youtube](https://www.youtube.com/playlist?list=PLAqhIrjkxbuWI23v9cThsA9GvCAUhRvKZ) lecture series & exercises in Jupyter Notebook. The notebooks go into extreme details to ensure a proper, robust fundamental understanding of the deep learning concepts being covered. This lecture series covers neural networks and how to build them from scratch in code. The course starts with the basics of backpropagation, then proceeds to multi-layer perceptrons (MLPs), convolutional neural networks (CNNs), and finally builds up to modern deep neural networks like generative pre-trained transformers (GPTs). The course also introduces and covers diagnostic tools for understanding neural networks dynamics and performance. Finally, this course covers the basics of tokenization, byte-pair encoding (BPE), and how to build a tokenizer from scratch. The field of focus in this course is language modeling (LM) because not only are language models a superb place to learn deep learning but also most of the skills learned here are immediately transferable to other fields of deep learning such as computer vision (CV). 

```python
[NN] ---> [MLP] ---> [CNN] ---> [GPT] ---> [BPE] ---> [GPT-2]
```

---

### Explore More of My Work

This repository is part of a broader collection of implementations, learning resources, and independent ML engineering projects.

**Learning Resources & Implementations**
- **Deep Learning:** [Deep Learning Models](https://github.com/chizkidd/deep-learning-models) · [Transformers from Scratch](https://github.com/chizkidd/transformers-from-scratch) · [Computer Vision (EECS 498)](https://github.com/chizkidd/EECS498-Deep-Learning-for-Computer-Vision)
- **Reinforcement Learning:** [Sutton & Barto Interactive Notes](https://chizkidd.github.io/rl-sutton-barto-notes/) · [Deep RL Course & 16 Trained Agents](https://github.com/chizkidd/huggingface-deep-RL-course)
- **Other Courses:** [Michael Nielsen's Neural Networks & Deep Learning](https://github.com/chizkidd/mnielsen-neural-networks-and-deep-learning) · [fast.ai Practical Deep Learning](https://github.com/chizkidd/fastai)

**Independent ML Research & Engineering**
- **LLM Inference:** [mini-vLLM](https://github.com/chizkidd/mini-vllm) · From-scratch inference engine, serving systems, and GPU benchmarking.
- **Low-Resource Speech:** [Igbo ASR Tonal Evaluation](https://github.com/chizkidd/igbo-asr-tonal-evaluation) · Diagnostic evaluation of tonal preservation in speech recognition.

---

|  | Notebook | Exercise 
| --- | --- | --- 
| Micrograd | [Micrograd](001_micrograd/micrograd.ipynb) | [Micrograd Exercises](001_micrograd/micrograd_exercises.ipynb) 
| Makemore 1 | [Bigrams](002_makemore_Bigrams/makemore_Bigrams.ipynb) | [Bigrams Exercises](002_makemore_Bigrams/bigram_exercises.ipynb)
| Makemore 2 | [MLP](003_makemore_MLP/makemore_MLP.ipynb) | [MLP Exercises](003_makemore_MLP/MLP_exercises.ipynb) 
| Makemore 3 | [BatchNorm](004_makemore_BatchNorm/makemore_BatchNorm.ipynb) | [BatchNorm Exercises](004_makemore_BatchNorm/BatchNorm_exercises.ipynb) 
| Makemore 4 | [BackProp](https://github.com/chizkidd/Karpathy-Neural-Networks-Zero-to-Hero/blob/main/005_makemore_BackpropNinja/makemore_Backprop.ipynb) | --- 
| Makemore 5 | [Wavenet](006_makemore_WaveNet/makemore_WaveNet.ipynb) | [Wavenet Exercises](006_makemore_WaveNet/WaveNet_Exercises.ipynb)
| GPT | [GPT](007_GPT/gpt.ipynb) | [1, 2a](007_GPT/ex1-2a.ipynb), [2b](007_GPT/ex2b.ipynb), [3](007_GPT/ex3.ipynb)
| minBPE | [minBPE](008_minBPE/minbpe.ipynb) | [minBPE Exercises](008_minBPE/minbpe-exercises.ipynb)
| GPT-2 | [GPT-2](009_GPT2/gpt-2-from-scratch.ipynb) | ---

Still Ongoing... 

-----

## References

- [micrograd Repository](https://github.com/karpathy/micrograd)
- [makemore Repository](https://github.com/karpathy/makemore)
- [GPT Repository](https://github.com/karpathy/ng-video-lecture)
- [minBPE Repository](https://github.com/karpathy/minBPE)
- [nanoGPT Repository](https://github.com/karpathy/nanoGPT)

## Acknowledgments

Thank you Andrej Karpathy for creating and sharing the **"Neural Networks: Zero to Hero"** tutorial lecture series on [Youtube](https://www.youtube.com/playlist?list=PLAqhIrjkxbuWI23v9cThsA9GvCAUhRvKZ) & [Github](https://github.com/karpathy/nn-zero-to-hero/tree/master). Your dedication and expertise has made this resource possible. Find more of Andrej's work on his [GitHub](https://github.com/karpathy), [Twitter](https://x.com/karpathy), [Website](https://karpathy.ai) and [AI native school, Eureka Labs](https://github.com/EurekaLabsAI).

## License

This repository is licensed under the MIT License. Feel free to use the provided materials for educational purposes, but please attribute the original content to Andrej Karpathy.

