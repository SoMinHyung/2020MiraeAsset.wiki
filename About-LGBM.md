## 1. Light - gbm

<br/>

### (0) 설치

    !pip install lightgbm==2.2.3

상위버전에서는 feature가 한글이면 인식을 하지 못한다고 함.

<br/>


### (1) 개요 

Light GBM은 Gradient Boosting 프레워크로 Tree 기반 학습 알고리즘이다.

기존의 Tree 알고리즘과 다른 점은 Light GBM은 Tree가 수직적으로 확장되는 반면에 다른 알고리즘은 Tree가 수평적으로 확장된다는 점이다. 

즉, Light GBM은 leaf-wise 인 반면 다른 알고리즘은 level-wise 이다. 

확장하기 위해서 max delta loss를 가진 leaf를 선택하게 된다. 

동일한 leaf를 확장할 때, leaf-wise 알고리즘은 level-wise 알고리즘보다 더 많은 loss, 손실을 줄일 수 있다.

![](https://user-images.githubusercontent.com/11614046/93543679-2d15c200-f997-11ea-963f-c50c4a2d631d.png)


<br/>

장점 :  Light GBM은 큰 사이즈의 데이터를 다룰 수 있고 실행시킬 때 적은 메모리를 차지합니다. 또 결과의 정확도에 초점을 맞춰서 학습한다.


단점 : 파라미터가 100개가 넘어서 사용하기 복잡한 부분이 있다.


<br/>

### (2) 파라미터

1. max_depth : Tree의 최대 깊이를 말합니다. 이 파라미터는 모델 과적합을 다룰 때 사용됩니다. 만약 여러분의 모델이 과적합된 것 같다고 느끼신다면 제 조언은 max_depth 값을 줄이라는 것입니다. 

2. min_data_in_leaf : Leaf가 가지고 있는 최소한의 레코드 수입니다. 디폴트값은 20으로 최적 값입니다. 과적합을 해결할 때 사용되는 파라미터입니다.


3. feature_fraction : Boosting (나중에 다뤄질 것입니다) 이 랜덤 포레스트일 경우 사용합니다. 0.8 feature_fraction의 의미는 Light GBM이 Tree를 만들 때 매번 각각의 iteration 반복에서 파라미터 중에서 80%를 랜덤하게 선택하는 것을 의미합니다. 

4. bagging_fraction : 매번 iteration을 돌 때 사용되는 데이터의 일부를 선택하는데 트레이닝 속도를 높이고 과적합을 방지할 때 주로 사용됩니다. 

5. early_stopping_round : 이 파라미터는 분석 속도를 높이는데 도움이 됩니다. 모델은 만약 어떤 validation 데이터 중 하나의 지표가 지난 early_stopping_round 라운드에서 향상되지 않았다면 학습을 중단합니다. 이는 지나친 iteration을 줄이는데 도움이 됩니다. 

6. lambda : lambda 값은 regularization 정규화를 합니다. 일반적인 값의 범위는 0 에서 1 사이입니다. 

7. min_gain_to_split : 이 파라미터는 분기하기 위해 필요한 최소한의 gain을 의미합니다. Tree에서 유용한 분기의 수를 컨트롤하는데 사용됩니다. 

8. max_cat_group : 카테고리 수가 클 때, 과적합을 방지하는 분기 포인트를 찾습니다. 그래서 Light GBM 알고리즘이 카테고리 그룹을 max_cat_group 그룹으로 합치고 그룹 경계선에서 분기 포인트를 찾습니다. 디폴트 값은 64 입니다. 

<br/>

### (3) 핵심 파라미터


1. Task : 데이터에 대해서 수행하고자 하는 임무를 구체화합니다. train 트레이닝일 수도 있고 predict 예측일 수도 있습니다. 

2. application : 가장 중요한 파라미터로, 모델의 어플리케이션을 정하는데 이것이 regression 회귀분석 문제인지 또는 classification 분류 문제인지를 정합니다. Light GBM에서 디폴트는 regression 회귀분석 모델입니다. 
- regression: 회귀분석 
- binary: 이진 분류 
- multiclass: 다중 분류 

3. boosting : 실행하고자 하는 알고리즘 타입을 정의합니다. 디폴트값은 gdbt 입니다. 
- gdbt : Traditional Gradient Boosting Decision Tree
- rf : Random Forest
- dart : Dropouts meet Multiple Additive Regression Trees
- goss : Gradient-based One-Side Sampling
- num_boost_round : boosting iteration 수로 일반적으로 100 이상입니다. 

4. learning_rate : 최종 결과에 대한 각각의 Tree에 영향을 미치는 변수입니다. GBM은 초기의 추정값에서 시작하여 각각의Tree 결과를 사용하여 추정값을 업데이트 합니다. 학습 파라미터는 이러한 추정에서 발생하는 변화의 크기를 컨트롤합니다. 일반적인 값은 0.1, 0.001, 0.003 등등이 있습니다. 

5. num_leaves : 전체 Tree의 leave 수 이고, 디폴트값은 31입니다. 


6. device : 디폴트 값은 cpu 인데 gpu로 변경할 수도 있습니다. 




## 출처 : https://nurilee.com/lightgbm-definition-parameter-tuning/