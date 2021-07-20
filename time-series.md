## Autoregressive Integrated Moving Average (ARIMA) 
 - AR (Autoregression) + MA (Moving Average) 
   + AR : 자기상관성. 이전 자신의 관측값이 이후 자신의 관측값에 영향을 준다. 
   +MA : 예측 오차를 이용하여 미래 예측 
 - Stationary 를 가정한다. (평균, 분산이 시간에 따라 일정한 성질) 
 - 정상성을 나타내지 않는 경우, 
   + 변동폭이 일정하지 않은 경우 → 로그 변환
   + 추세, 계절성이 존재하는 경우 → 차분 (differencing, y_t - y_(t-1))
 - AutoCorrelation Function (ACF) 
   + 시차에 따른 일련의 자기 상관을 의미하며 시차가 커질수록 ACF 는 0에 가까워진다.
   + 정상 시계열은 빠르게 0에 수렴하며, 비정상 시계열은 천천히 감소하고 종종 큰 양수 값 가짐
 - Augmented Dickey-Fuller (ADF) test
   + H0 : 정상성을 만족하지 않는다.
   + H1 : 정상성을 만족한다. 
   + p-value 가 0.05 넘으면 정상성을 만족하지 못함. 

## Prophet 
 - 전체 시계열 관련 책 : https://otexts.com/fppkr/tspatterns.html

 - 쉽게 설명한 prophet : https://gorakgarak.tistory.com/1255
   + (https://peerj.com/preprints/3190.pdf) 