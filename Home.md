# Selected Papers on using Deep Learning for NLP and Text Analytics

## Paragraph Vectors

http://cs.stanford.edu/~quocle/paragraph_vector.pdf

Abstract Many machine learning algorithms require the input to be represented as a fixed-length feature vector. When it comes to texts, one of the most common fixed-length features is bag-of-words. Despite their popularity, bag-of-words features have two major weaknesses: they lose the ordering of the words and they also ignore semantics of the words. For example, “powerful,” “strong” and “Paris” are equally distant. In this paper, we
propose Paragraph Vector, an unsupervised algorithm that learns fixed-length feature representations from variable-length pieces of texts, such as sentences, paragraphs, and documents. Our algorithm represents each document by a dense vector which is trained to predict words in the document. Its construction gives our algorithm the potential to overcome the weaknesses of bag-ofwords models. Empirical results show that Paragraph Vectors outperform bag-of-words models as well as other techniques for text representations. Finally, we achieve new state-of-the-art results on several text classification and sentiment analysis tasks.

## Document Embedding with Paragarph Vectors

http://125.178.23.34/wp-content/uploads/2014/12/Document-Embedding-with-Paragraph-Vectors.pdf

Abstract: Paragraph Vectors has been recently proposed as an unsupervised method for learning distributed representations for pieces of texts. In their work, the authors showed that the method can learn an embedding of movie review texts which can be leveraged for sentiment analysis. That proof of concept, while encouraging,
was rather narrow. Here we consider tasks other than sentiment analysis, provide a more thorough comparison of Paragraph Vectors to other document modelling algorithms such as Latent Dirichlet Allocation, and evaluate performance of the method as we vary the dimensionality of the learned representation. We benchmarked
the models on three document similarity tasks, two from Wikipedia, one from arXiv. We observe that the Paragraph Vector method performs significantly better than LDA on two of the tasks, and propose a simple improvement to enhance embedding quality. Somewhat surprisingly, we also show that much like word embeddings, vector operations on Paragraph Vectors can perform useful semantic results. 

## Convolutional Neural Networks for Sentence Classification

http://emnlp2014.org/papers/pdf/EMNLP2014181.pdf

Interesting comparisons are presented on different sentence classification datasets.

Source Code: https://github.com/yoonkim/CNN_sentence/blob/master/conv_net_classes.py