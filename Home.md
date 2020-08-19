## Resources for `Graph Embedding`

#### Lectures

* [CS224W : Machine Learning with Graphs](http://web.stanford.edu/class/cs224w/)
* [NLP-Progress: Relation Prediction](http://nlpprogress.com/english/relation_prediction.html)
    > Repository to track the progress in Natural Language Processing (NLP), 
including the datasets and the current state-of-the-art for the most common NLP tasks.

#### Blogs

* [Knowledge Graph: The Perfect Complement to Machine Learning](https://towardsdatascience.com/knowledge-graph-bb78055a7884)
* [A gentle Introduction to Graph Embeddings](https://medium.com/towards-artificial-intelligence/a-gentle-introduction-to-graph-embeddings-c7b3d1db0fa8)
* [Deep Learning on Graphs: Successes, Challenges, and next steps](https://towardsdatascience.com/deep-learning-on-graphs-successes-challenges-and-next-steps-7d9ec220ba8)

##### Translation-Based model 관련

    Knowledge Graph은 주로 Translation-Based Model 위주로 발전해왔고,
    `TransE` -> `TransH` -> `TransR` -> `CompleX` ...
    와 같은 순서로 모델이 발전되었음.

* [Translating Embeddings(TransE)](http://pyvandenbussche.info/2017/translating-embeddings-transe/)
    > TransE가 정확히 어떤 식으로 동작하는지를 정리
* [Summary of Translate Model for Knowledge Graph Embedding](https://towardsdatascience.com/summary-of-translate-model-for-knowledge-graph-embedding-29042be64273)
* [Learning Entity and Relation Embedding for Knowledge Graph Completion](https://learniiing.tistory.com/5)
    > Knowledge Graph에 대한 핵심 모델 중 하나인 TransE, transH, transR을 비교한 글

##### Random-Walk Based Model 관련

* [한글 자료 : random walks + Word2Vec](https://medium.com/@harry_41860/%EA%B7%B8%EB%9E%98%ED%94%84-%EC%9E%84%EB%B2%A0%EB%94%A9-%EC%9A%94%EC%95%BD-a0a34527bb3f)
* [Random Walk in Node Embeddings(DeepWalk, Node2Vec, LINE, and GraphSAGE)](https://medium.com/towards-artificial-intelligence/random-walk-in-node-embeddings-deepwalk-node2vec-line-and-graphsage-ca23df60e493)

#### github repositories

* [sergibro/github-recommendations](https://github.com/sergibro/github-recommendations)
* [facebookresearch/kbc](https://github.com/facebookresearch/kbc)
* [facebookresearch/PyTorch-BigGraph](https://github.com/facebookresearch/PyTorch-BigGraph)
* [DeepGraphLibrary](https://www.dgl.ai/)
* [phanein/DeepWalk](https://github.com/phanein/deepwalk)
* [OpenKE - An Open-source Framework for Knowledge Embedding](http://139.129.163.161/home)
* [ZichaoHuang/TransE](https://github.com/ZichaoHuang/TransE)


#### Papers

* [A Survey on Knowledge Graphs: Representation, Acquisition and Applications](https://arxiv.org/pdf/2002.00388.pdf)
* [REV2: Fraudulent user Prediction in Rating Platforms](https://cs.stanford.edu/~srijan/pubs/rev2-wsdm18.pdf) : Graph 관계를 바탕으로 사기 행동을 판별