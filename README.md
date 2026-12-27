# Backpropagation from Scratch with NumPy

**A neural network reads a handwritten 7 as a 1. Can we fix that mistake and still recognize a real 1?**

[![Watch the backpropagation walkthrough on YouTube](https://i.ytimg.com/vi/mSCYGKGXeXo/maxresdefault.jpg)](https://youtu.be/mSCYGKGXeXo)

[**Watch on YouTube**](https://youtu.be/mSCYGKGXeXo) · [**Open in Google Colab**](https://colab.research.google.com/github/Syed-Lateef/backpropagation/blob/main/backpropagation.ipynb) · [Read the notebook on GitHub](backpropagation.ipynb)

In Colab, choose **Runtime → Run all**. A CPU is enough. To follow each calculation at your own pace, press **Shift + Enter** one cell at a time.

You’ll build a neural network from scratch in NumPy, trace a gradient back to a single weight, and see what happens when two examples disagree. Then you’ll train on 60,000 handwritten digits and test on 10,000 new ones.

## Run locally

Download the repository using **Code → Download ZIP**, extract it, and run these commands from the extracted folder.

```bash
python -m pip install jupyterlab numpy matplotlib
python -m jupyter lab backpropagation.ipynb
```

## Check your results

The notebook starts with random weights and a fixed seed. Small numerical differences can accumulate during training. The final section uses saved weights from `checkpoints.npz` to reproduce the reference results, including **94.66% test accuracy**. It calculates each prediction from the image pixels.

The first run downloads [MNIST](https://storage.googleapis.com/tensorflow/tf-keras-datasets/mnist.npz) by Yann LeCun, Corinna Cortes and Christopher J. C. Burges. Keep `mnist.npz` next to the notebook to reuse it offline.

## Video narration

Read the [full ElevenLabs script](narration/elevenlabs/full-script.txt) or open [one of the 16 chapters](narration/elevenlabs/chapters). The text files include delivery cues like `[curious]` and `[surprised]` and omit timestamps.
