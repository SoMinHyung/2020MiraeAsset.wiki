## 1. Light - gbm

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

