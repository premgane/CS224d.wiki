# NLP

Perfect understanding of language is too tightly bound with Artificial General Intelligence, so we won't touch that.

Major focus will be on syntactic analysis and semantic interpretation.

Lots of applications.

# What is Deep Learning (DL)?

Subfield of machine learning. In most ML, humans need to do feature engineering and representing the data in the best way. Deep Learning, ideally, does that own its own.

DL at its best can lower the amount of domain knowledge you need.

**Representation learning** attempts to automatically good features/representations. It figures out how to represent the data.

Word vectors are "shallow models," not deep, but it's a good starting point. So we'll cover that next lecture.

## History of DL

DL includes graphical and probabilistic generative models, but we won't focus on those. We focus on only the neural networks.

Similar to stacking logistic regression units, but DL has some interesting modeling principles (end to end learning, for example). Also, in some cases, DL is inspired by neuroscience -- but we'll avoid that in this course.

We won't be taking a historical approach, just looking at what works well on NLP now.

# Motivations for DL

Manually designing features is hard. Learned features are easy to adapt, fast to learn.

DL is flexible, universal, learnable framework for representing real-world data/knowledge.

DL can learn in both an unsupervised and a supervised way.

## Why is it relevant now?

Improved performance, first in speech & vision, then in NLP. Reasons:

- DL benefits from lots of data.
- Faster machines and multicore CPU/GPU. Deep learning is highly parallelizable.
- New models, algorithms, ideas.

# Breakthroughs

1. Take large datasets of speech, predict phonemes and words.
1. Up until around 2013, most DL groups were focusing on computer vision. "ImageNet Classification with Deep Convolutional Neural Networks" by Krizhevsky et al., 2012.
1. Deep NLP. Take goals of NLP and use DL methods to solve them end-to-end.
  1. Levels: speech, morphology, syntax, semantics
  1. Applications: Machine Translation, Sentiment, Question-Answering

# Layers/Levels of NLP representation

## Phonology

Traditional: Phonemes.

DL: predict phonemes/words from sound features and represent them as vectors. No need to make fine distinctions between phonemes.

## Morphology

Traditional: Morphemes. Prefixes, stems, suffixes.

DL: every morpheme is a vector; combine prefix-, stem-, suffix-vectors into one vector. Thang et al. 2013.

## Word vectors

DL: Learn certain words are related to certain other words. Map words into a vector space.

## Syntax

Traditional: phrases like NP, VP, PP, etc.

DL: every word and every phrase is a vector. Combines multiple vectors into one vector. Socher et al. 2011.

## Semantics

Traditional: lambda calculus, carefully engineered. No notions of similarity or fuzziness of language. "Mary likes Sally" vs. "Mary and Sally enjoy hanging out together" cannot be represented as having similar meanings.

DL: every word, phrase, and logical expression is a vector. Combines multiple vectors into one vector. We can make huge gains in the entailment problem. Can even learn transitive logic. Bowman et al. 2014.

# Applications

## Sentiment Analysis

Traditional: curated sentiment dictionaries. Bag of words representations. Hand-designed negation features.

DL: Same model as above: represent words, phrases, sentences, as vectors. Recursive Neural Network.

## Question Answering

Traditional: lots of feature engineering. Capture world and other knowledge. Regex. Berant et al., 2014.

DL: Same DL model can be used. Facts are stored/represented in vectors somehow.

## Machine Translation

Traditional: Lots of different techniques. Usually large, complex systems. Maybe even interlingua.

DL: Vectors act as the interlingua. E.g., "Sequence to Sequence Learning with Neural Networks" by Sutskever et al., 2014; Luong et al., 2016.

Metamind's [Dynamic Memory Network](https://www.metamind.io/dmn) website can do:
- sentiment analysis
- parts of speech tagging
- named entity recognition

# Next up

How to represent words as vectors.