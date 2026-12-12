# 건강 상태와 생활 습관에 따른 청력 예측

## 프로젝트 소개
나이, 건강 상태, 흡연 여부, 소음 경험 등의 정보를
이용하여 오른쪽 귀의 고주파 청력을 예측하였다.

## 데이터 출처
미국 국민건강영양조사(NHANES)
- 2011~2012년
- 2015~2016년

https://wwwn.cdc.gov/nchs/nhanes/

## 사용 모델
CatBoostRegressor

## 실행 방법
1. ipynb 파일을 다운로드하여 Google Colab에서 연다.
2. hearing_data.csv 파일을 Colab에 업로드한다.
3. 런타임에서 모두 실행을 선택한다.

## 최종 테스트 결과
- MAE: 12.1573
- MSE: 280.6791
