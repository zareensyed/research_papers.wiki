# Selected Papers on using Deep Learning for NLP and Text Analytics

## Paragraph Vectors

***

Q.V. Le, and T. Mikolov, "Distributed Representations of Sentences and Documents ICML", 2014.
http://cs.stanford.edu/~quocle/paragraph_vector.pdf

This paper presents an approach for computing embeddings for variable size text that can be sentences, paragraphs or even documents. It overcomes the loss of ordering in BOW representations by modeling context. Results presented in the paper show that it has outperformed other approaches. 

Tested on: several text classification and sentiment analysis tasks.

Note: There is discussion in different groups that no one has been able to reproduce the results, even the co-author.

Available open source code:
* https://github.com/JonathanRaiman/PVDM

## Document Embedding with Paragarph Vectors



http://125.178.23.34/wp-content/uploads/2014/12/Document-Embedding-with-Paragraph-Vectors.pdf

Abstract: Paragraph Vectors has been recently proposed as an unsupervised method for learning distributed representations for pieces of texts. In their work, the authors showed that the method can learn an embedding of movie review texts which can be leveraged for sentiment analysis. That proof of concept, while encouraging,
was rather narrow. Here we consider tasks other than sentiment analysis, provide a more thorough comparison of Paragraph Vectors to other document modelling algorithms such as Latent Dirichlet Allocation, and evaluate performance of the method as we vary the dimensionality of the learned representation. We benchmarked
the models on three document similarity tasks, two from Wikipedia, one from arXiv. We observe that the Paragraph Vector method performs significantly better than LDA on two of the tasks, and propose a simple improvement to enhance embedding quality. Somewhat surprisingly, we also show that much like word embeddings, vector operations on Paragraph Vectors can perform useful semantic results. 

## Convolutional Neural Networks for Sentence Classification

***

http://emnlp2014.org/papers/pdf/EMNLP2014181.pdf

Interesting comparisons are presented on different sentence classification datasets.

Source Code: https://github.com/yoonkim/CNN_sentence/blob/master/conv_net_classes.py