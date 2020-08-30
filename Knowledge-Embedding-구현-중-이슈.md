### 구현체

* [vienna-project/graphembedding](https://github.com/vienna-project/graphembedding)

Github에 종속되어 있는 Knowledge Embedding Model이 아닌, 어떤 형태의 Knowledge Graph라도 학습가능하도록 만들었습니다. 코드의 단순함, 사용의 편리성에 초점을 맞추어 설계했습니다.

### 왜 직접 구현하였는가

Knowledge Embedding에 대한 구현체는 깃헙에 부족했습니다. 크게 [Pytorch-biggraph](https://github.com/facebookresearch/PyTorch-BigGraph)와 [openKE](https://github.com/thunlp/OpenKE)이 있었습니다. Pytorch-biggraph의 경우에는 분산 처리에 특화된 구현체로, 오히려 작은 Graph을 학습시킬때에는 성능이 저하될 우려가 있다고 밝혀져 있습니다. 또한 API가 매우 불편하게 되어 있다는 점에서 매력도가 떨어졌습니다. openKE는 Tensorflow로 구현되어 있지만, 데이터 샘플링하는 부분을 C++로 구현했습니다. 이는 코드의 유지보수를 어렵게 하기 때문에 매력적이지 않았습니다. 기존 리파짓토리의 구현체를 이용하는 대신, 직접 모형을 구현하기로 하였습니다.
여러 머신러닝/ 딥러닝 논문과 같이, 놓치면 학습이 잘 되지 않는 세부적인 구현 이슈들이 존재하였습니다. 이를 간략히 정리해보고자 합니다.

### 이슈 정리

##### 1. 배치 단위 샘플링

*Complex Embeddings for Simple Link Prediction* 논문에는 Negative Sampling에 대해 언급되어 있습니다.
> Both datasets contain only positive triplets. As in Bordes et al. (2013b), we generated negatives using the local closed world assumption. That is, for a trkple, we randomly change either the subject or the object at random, to form a negative example. **This negative sampling is performed at runtime for each batch of training positive examples.**

negative Sampling은 배치단위에서 진행해야 합니다. 예를 들어 *(h, r, t)*이라는 positive triplet이 존재한다고 해봅시다. 이를 negative Sampling한 케이스(*(h',r, t), (h,r,t') 등*)들은 *(h, r, t)*와 같은 배치에 존재하여, 동시에 학습해야 한다는 것입니다. 초기에 작성했던 sampling 코드에서는 확률적으로 일부 case를 corrupted하여 negative sampling하는 방식으로 구현하였습니다. 이러한 방식으로는 모델 학습이 실패했습니다. 논문에는 이 현상이 따로 서술되어 있지 않습니다. 제가 추측하기로는, Positive Sample과 Negative Sample의 학습 시점을 통일시켜야 하지 않을까로 생각이 듭니다. 왜냐하면, complEx모델의 경우, Score function은 Re<h,r,t>로, head, relation, tail의 interaction으로 학습됩니다. 이때 positive sample과 negative sample이 각기 다른 배치에 있다면, 서로 다른 가중치의 상황에서 업데이트 되기 때문에 학습의 방향이 올바르지 못하지 않을까로 생각이 듭니다. 

##### 2. Relation 별 샘플링

relation 별로 relation에 대응하는 head와 tail 내 node의 분포는 서로 상이합니다. 심지어 어떠한 relation에서는 특정 head나 tail이 등장하면 안될 수도 있습니다. 이 때문에 Negative Sampling을 수행할 때, relation을 기준으로 그룹핑을 지어주고, relation 별로 negative Sampling을 적용 후 취합하는 방식이 보다 적절한 방식의 샘플링이 됩니다. tf.data.Dataset의 interleave 메소드를 통해 손쉽게 구현할 수 있었습니다.

##### 3. class weight 설정

complEx 모델에서 중요한 HyperParameter 중 하나는 Negative Sample의 갯수(num_neg)입니다. 성능에 가장 많은 영향을 주는 지표 중 하나인 num_neg은 증가할수록 정확도는 높아지지만, 학습 시간이 길어집니다. 아래는 논문에서 negative sample 별로 성능(MRR)이 얼마나 갱신되었는지를 보여주는 지표입니다. 

![](https://imgur.com/d749qY2.png)

이 때 num_negs가 커질수록 역으로 각 negative sample에 대한 weight는 줄어야 합니다. 따로 줄이지 않으면, 하나의 배치 내에는 negative sample이 대부분을 차지하기 때문에, 모형이 모든 sample에 negative을 반환하는 방향으로 학습에 실패하게 됩니다. 이를 해결하기 위해서는 negative sample의 갯수만큼 각 negative sample에 나누어 주어야 합니다. 

##### 4. 필수적인 Adagrad

Matrix Factorization, Knowledge Embedding에서 사용되는 Optimizer로 Adagrad가 가장 애용됩니다. 영상에서 주로 쓰이는 Adam은 해당 모델에서는 여기서는 되려 나쁜 효과를 초래합니다. Knowledge Embedding의 Embedding Weight들의 학습 빈도는 데이터의 분포에 따릅니다. 보통 데이터에는 파레토 법칙처럼 몇가지 케이스가 전체 데이터셋을 차지하고 있습니다. 이 때문에 불균형하게 학습되는 Embedding Weight들은 특정 가중치만 학습할 수 있게 됩니다. 이 때문에 Adaptive Learning의 방식으로 학습하는 Adagrad는 자주 등장한 embedding weight는 적게 학습시키고, 적게 등장한 embedding weight는 많이 학습시키는 방식을 취하게 됩니다. 

##### 5. 정규화

Matrix Factorization과 달리, Tensor Factorization은 Nuclear 3-Norm을 이용합니다. 각 임베딩 벡터의 세제곱 합을 줄이는 방향으로 정규화를 합니다. 이 때 중요한 것중 하나는 전체 임베딩 벡터가 아닌, **현재 샘플링된 triplets**에 대한 임베딩 벡터만 학습에 이용해야 합니다. 임베딩 벡터의 출현빈도가 매우 극단적이기 때문에, 전체 임베딩 벡터로 해버리면, 등장이 적었던 임베딩 벡터들은 거의 0으로 수렴해버리는 문제가 발생합니다. 그러기 때문에, 현재 샘플링된 triplets만 학습에 참여하도록 손실함수를 구현해야 합니다. 

