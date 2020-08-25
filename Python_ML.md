[DAY01] Dataset & Performance metrics 
======================================

□ Dataset split 


[최진 / Jin Choi]
하나의 폴더에 여러 파일들이 있을 경우
df_list 로 가져와서 concat 을 시켜주는 게 일반적

[최진 / Jin Choi] 2020-08-24 10:10
Why 데이터 모판 
 - train / test set 의 각 column 을 같은 전처리 적용
 - 데이터에 따라 train 만 있고 test 존재하지 않음 -> 초기 데이터 전처리 시 규칙을 만들어야 함. 
 - 데이터 분포를 넓게 볼 수 있음

[최진 / Jin Choi] 2020-08-24 10:11
EDA ? Feature Engineering 알고 있다는 가정 하에

[최진 / Jin Choi] 2020-08-24 10:15
test / train split

[최진 / Jin Choi] 2020-08-24 10:24
성능 측정을 위해 data를 나누는 방법
  DL / Boosting 
 튜닝을 할 때 새로운 데이터를 넣은게 아니라 처음에 넣은 데이터를 (validation data) 넣어서 튜닝

[최진 / Jin Choi] 2020-08-24 10:28
98 : 1 : 1
데이터가 충분히 많다면 ~ 혹은 6:2:2 로 나누자

[최진 / Jin Choi] 2020-08-24 10:52
데이터가 적을 때에는 k-fold cross validation

[최진 / Jin Choi] 2020-08-24 11:01
leave one out (LOO) : 한번에 한 개의 데이터만 test set 으로 사용 → 총 k 번 iteration

[최진 / Jin Choi] 2020-08-24 11:02
모두 sklearn.model_selection 에서 import 하여 사용가능

[최진 / Jin Choi] 2020-08-24 11:05
https://scikit-learn.org/stable/model_selection.html

[최진 / Jin Choi] 2020-08-24 11:06
층화 추출 Stratified sampling : 원본 데이터의 y 또는 그룹의 비율을 고려하여 샘플링 실행

[최진 / Jin Choi] 2020-08-24 11:10
pandas 의 Series 
 - pd.Series(list) 가 있다면 index 와 values 가 동시에 들어간다. 
 - pd.Series(list, index=index_list) 를 사용하면 index 를 직접 지정해줄 수 있음
 - pd.Series(dictionary) dict 형태를 넣어주면 이에 맞게 key (index) : val (data) 로 series 생성

[최진 / Jin Choi] 2020-08-24 11:11
https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.Series.html




# Performance metrics

 - Model : 고양이와 개를 분류하는 Classification / 상품의 판매량 혹은 주식의 가격 예측하는 Regression

## □ Regression model 
 ### - Scale-dependent Errors 
   * RMSE (Root Mean Squared Error)  
     + 단점 : 예측 대상의 크기에 영향을 받는다. 
> <img width="300" src="https://wikimedia.org/api/rest_v1/media/math/render/svg/e258221518869aa1c6561bb75b99476c4734108e"><br/>

```python
from sklearn.metrics import mean_squared_error
RMSE = mean_squared_error(y, y_pred)**0.5
```

 ### - Percentage Errors
   * MAPE (Mean Absolute Percentage Error)  
     + 단점 : 실제값이 1보다 작으면 MAPE 는 무한대에 가까운 값이 나올 수 있음.   
> <img width="300" src="https://wikimedia.org/api/rest_v1/media/math/render/svg/961e2d315e7269f820104c7b4b422f840104be2c"><br/>

 ### - Scaled Errors
   * MASE (Mean Absolute Scaled Error)  
     + 예측값과 실제값의 차이를 평소에 움직이는 평균 변동폭으로 나눈 값. 
     + MAPE 가 오차를 실제 값으로 나누었지만, MASE 는 평소 변동폭에 비해 얼마나 오차가 나는지를 측정하는 기준. 
     + 변동성이 큰 지표와 변동성이 낮은 지표를 같이 예측할 때 유용. 
> <img width="800" src="https://wikimedia.org/api/rest_v1/media/math/render/svg/e29dc835adfb565ab696e46f5c5b8df9f18ffb9c"><br/>

 ### - 문제의 특성에 맞는 loss function 을 선택하여 모델에 적용하자 !

```python
from keras import losses
model.compile(loss=losses.mean_squared_error, optimizer='sgd')
```

> Link: [Memory_Segment](https://brunch.co.kr/@chris-song/34, "Regression 모델 평가 방법") 


## □ Classification model 

[최진 / Jin Choi] 2020-08-24 11:24
1. regression metrics
 1) root mean squared error (RMSE) : RMSE 값이 27 이면 무슨 의미일까 ? 
 2) R squared = 1 - (MSE/(1/N)*sum(y_i-y_mean)^2) 
 3) mean absolute error (MAE) : 편차에 대한 절대값의 평균.



[최진 / Jin Choi] 2020-08-24 11:51
confusion matrixs (혼합 행렬) : 실제와 예측 레이블의 일치 개수를 matrix 형태로 표현



[최진 / Jin Choi] 2020-08-24 11:57
https://datascienceschool.net/view-notebook/731e0d2ef52c41c686ba53dcaf346f32/

[최진 / Jin Choi] 2020-08-24 12:01
불균일한 dataset 종류
 - 하버드 입학 지원자의 합격률은 2 % 인데 우리 모델은 다 떨어진다고 예상하면 정확도는 0.98 이지만, Accuracy 만으로만 모든 data를 처리할 수는 없음.

[최진 / Jin Choi] 2020-08-24 12:03
imbalanced data 가 대부분이기 때문에 
딥러닝에서 이를 더 잘 다룬다. 머신 러닝에서는 (통계 기반의) ...

ML (통계학 기반의 모델) / DL (NN 모델들)
최근 딥러닝에서 여러 기법으로 imbalance data 적용한 사례가 많아서 사례 소개정도만 할 예정..

[최진 / Jin Choi] 2020-08-24 12:03
이러한 경우에는 정밀도 (Precision) 을 사용한다.

[최진 / Jin Choi] 2020-08-24 12:05
정밀도는 trade off 가 있음


□ Imbalanced data


[최진 / Jin Choi] 2020-08-24 12:05
https://databuzz-team.github.io/2018/10/21/Handle-Imbalanced-Data/

[최진 / Jin Choi] 2020-08-24 12:08
https://towardsdatascience.com/handling-imbalanced-datasets-in-deep-learning-f48407a0e758

[최진 / Jin Choi] 2020-08-24 12:08
https://towardsdatascience.com/methods-for-dealing-with-imbalanced-data-5b761be45a18

[최진 / Jin Choi] 2020-08-24 12:10
Sensitivity, Recall 민감도 : 실제 긍정 데이터 중 긍정이라고 예측한 비율.
얼마나 잘 긍정이라고 예측하는지 ? 
요새는 recall 이라고부름

[최진 / Jin Choi] 2020-08-24 12:14
precision 과 recall 은 trade off 이기 때문에
F1 Score 이라는 통합적 지표가 존재한다..!
F1 = 2 ((precision * recall) / (precision + recall))

[최진 / Jin Choi] 2020-08-24 12:15
학사 경고 예측 --> recall
암을 예측 --> precision (아무나 암이라고 하면 리스크가 크다..!)

[최진 / Jin Choi] 2020-08-24 12:16
precision recall curve 사용하여 예측 확률 threshold 변화시켜 precision/recall 측정

[최진 / Jin Choi] 2020-08-24 12:17
임지혜님/공인욱님/신아형님/김상갑님/이규홍님 및 기타 메일등

[최진 / Jin Choi] 2020-08-24 18:47
https://github.com/jjin-choi

[최진 / Jin Choi] 2020-08-24 18:49
jjin-choi / Cj+*

[최진 / Jin Choi] 2020-08-24 20:48
https://3months.tistory.com/325

[최진 / Jin Choi] 2020-08-24 20:49
https://blog.naver.com/PostView.nhn?blogId=youji4ever&logNo=221484324353&parentCategoryNo=&categoryNo=10&viewDate=&isShowPopularPosts=false&from=postView

[최진 / Jin Choi] 2020-08-24 20:49
https://m.blog.naver.com/youji4ever/221705683091

>> 2020년 8월 25일 화요일

[최진 / Jin Choi] 2020-08-25 08:44
1. 프로젝트 대상 데이터 및 프로젝트 목적 정하기
2. 프로젝트에서 검증하고 싶은 가설 정하기
3. 가설에 대한 확인 방법 (시각화, 통계 등) (EDA, Feature Engineering...) 
4. 기본적인 데이터 전처리 방향 정하기 (모델링) 
5. 데이터 정리 방향으로 전처리 진행

[최진 / Jin Choi] 2020-08-25 08:45
최종 산출물
1. 분석 대상 DATASET
2. 시각화 notebook 페이지
 - 3개 이상 가설과 그 가설 검증을 위한 시각화 결과물 
3. 예측 모델개발 notbook 페이지 
 - 전처리 모듈 개발하기
 - hyper parameter 등

[최진 / Jin Choi] 2020-08-25 08:46
dacon.io

[최진 / Jin Choi] 2020-08-25 09:12
지금 할일 
1. 데이터셋 선정 
2. 분석 주제 선정
3. 가설 선정



- 머신러닝 학습 방법들
Gradient descent based learning
Probability theory based learning
Information theory based learning  (우리가 할 것 !) 

- Entropy 
관련 내용 정리하기 
공식 
데이터의 label 이 존재할 확률, - 가 붙어있는 로그이기 때문에 확률이 1 이면 entropy 가 0
확률이 1 이라는 건 불확실성이 없으므로 entropy 가 0
확률이 작을수록 모호성이 커짐
 
growing a decision tree
 대상 라벨에 대해 어떤 attribute이 더 확실한 ㅈ어보를 제공하는가 ? 로 branch attribute 선택
확실한 정보 선택 기준은 알고리즘 별로 차이남
tree 생성 후 pruning 통해 tree generalization 시행

decision tree 특징
훈련 시간이 길고 메모리 공간 많이 사용
직관적 결과 표현
top-down / recursive / divide and conquer 기법
greedy 알고리즘 -> 부분 최적화 

관측치의 절대값이 아닌 순서가 중요 -> outlier 에 이점
자동ㅎ적 변수 부분 선택 
scaling 필요 없음

알고리즘

ID3 -> C4.5, CART
연속형 변수를 위한 regression tree 도 존재
\
Information gain
- 엔트로피 함수를 도입하여 branch splitting
- 엔트로피 사용하여 속성별 분류시 impurity 측정하는 지표 
- 전체 엔트로피 - 속성별 엔트로피로 속성별 information gain 계산
- 전체 데이터 d의 정보량, 속성 a로 분류시 정보량, a 속성의 정보 소득 등으로 구할 수 잇음 


---------------
C4.5 & Gini index
----------------

information gain 문제점
 : Attribute 포함된 값이 다양할수록 선택하고자 함 label 값도 작아져서 전체적으로 해당 attribute 의 entropy 가 줄어듦
이를보완하기 위해 C4.5 제안
log를 씌워서 평준화 시켜서 분할 정보 값을 대신 사용

CART 알고리즘 

gini index : entropy 와 비슷한 그래프가 그려짐 


https://scikit-learn.org/stable/modules/tree.html

tree 라는 알고리즘은, 
이는 되도록이면 branch 가 일어났을때 새로 생성되는 branch 를 모호성이 적은 방향으로 
y 라벨이 한족으로 많이 치우져서 있는 형태로 
측정하는 방법은 gini 와 entropy 를 쓸 수 있음. binary 형태로 구현되어있고 최근에는 gini 가 디폴트

---------------
Tree pruning
----------------

decision tree 생기는 문제점 : leaf node 가 너무 많은 경우 over-fitting 
impurity 또는 variance 는 낮은데, node에 데이터가 1개 
어떤 시점에서 tree pruning 해야할지?

방법: 
1) pre-pruning 사전에 값을 정하자 ! 5단계 이하는 내려가지 마 ~
하위 노드 개수, 하위 노드의 label 비율을 정한다. 
threshold 잡을 수가 없음. 실험적으로 잡을 수밖에 없음.. CHAID 등 사용
계산 효율이 좋고 작은 dataset 에서 잘 작동
속성을 놓칠 수 있음. under-fitting 가능성 높음

2) post-pruning 
오분류율 최소화 

머신러닝 교과서 !! 꼭 읽어보기

---------------
DT in sklearn
----------------

sklearn.tree.DecisionTreeClassifier

splitter 신경 안써두 댐
max_depth 깊게 들어가는 단계 

decision parameter 는 너무 많기 때문에 params = [] 리스트로 만들어서 append 하면 편하다

그리드 서치 (너무 방대해서 베이지안이나 다른 방식 써야하기도 함) 

모델에서 결과가 나왔을 때 어떤 feature 가 가장 중요한지 알려주는 장점 ! 



continuous attribute 나누기
- 불연속적 명목 데이터에 비해 나눌 수 있느 ㄴ구간이 많음
전체 데이터를 모두 기준점으로 하고, 중위값, 4분위수들을 기준점으로 한다.
y-class 값이 바꾸는 수를 기준점으로 한다. 

chart_studio 는 뭐하는 건지 plotly.figure_factory 는 ? 


house prices : advanced regression techniques 해보기

numetrical category feature 나눠서 해두면 나중에 보기 편함 

cross validation 사용해서 house_price_with_dt 해보기


sc82.choi@gachon.ac.kr