# Welcome to the EveNet wiki!


[WaveNet](https://deepmind.com/blog/wavenet-generative-model-raw-audio/) models have been successful in generating human voice in Text-to-Speech systems. Here we attempt to apply a similar approach to generate facial animations based on a sequence of [utterances, emotions, movements] combinations.

Our starting point will be [ibab's TensorFlow implementation of WaveNet](https://github.com/ibab/tensorflow-wavenet).

We expect that during the course of the project we will explore modifications to this architecture as well as completely different architectures.

## Outline

* Collect Training Set for the model
* Model Emotions (include facial expression and head movement)
* Model the mouth movements based on the spoken words 