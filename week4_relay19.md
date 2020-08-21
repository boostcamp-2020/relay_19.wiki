# 4주차 기능 : 테이블 값 데이터
 
> 참여 캠퍼들 : 강병영, 권지웅, 김석호, 김신우, 박재현, 장지석, 정택현, 조인택, 최동규, 허경영, 홍경표

## 기능 2: [거래가 예측 시스템]

> 축적된 데이터를 분석해서 부동산 매물을 등록하려는 사람에게 가격을 추천해준다.

### Contents

- [역할 설정](#역할-설정)
- [동작 흐름](#동작-흐름)
- [실행 화면](#실행-화면)
- [실행 영상](#실행-영상)
- 개발 과정
    - [UI 팀의 개발 과정](#ui-팀의-개발-과정)
    - [DATA 팀의 개발 과정](#data-팀의-개발-과정)
- [체크 포인트](#체크-포인트)
- [한줄평](https://github.com/boostcamp-2020/relay_19/wiki/week3_relay19#-한줄평)



---

###  역할 설정
1. **UI 팀** : MapKit과 예측한 거래가 출력
2. **Data 팀** : CoreML에서 regression를 사용하여 예측값 추출


- 팀원 분배

저희는 UI와 Data에 인원수를 정하지 않고 하고싶은 분야를 했습니다.

1. **UI 팀** : 강병영 박재현 조인택 허경영 홍경표
2. **Data 팀** : 권지웅 김석호 김신우 장지석 정택현 최동규


## 동작 흐름


<p align="center">
<img src="https://user-images.githubusercontent.com/23303023/90241260-a6d10200-de65-11ea-8f69-549a5621fc31.png" width="70%" align="center" />
<img width="70%" alt="_2020-08-14__5 03 17" src="https://user-images.githubusercontent.com/23303023/90241007-32965e80-de65-11ea-9719-dd5d2ffb9efa.png"  />
</p>

## 실행 화면



<p align="center">
<img src="https://user-images.githubusercontent.com/23303023/90242002-26ab9c00-de67-11ea-8cdf-79bc5e4c93b8.png" width="30%" />  

<img src="https://user-images.githubusercontent.com/23303023/90242004-27dcc900-de67-11ea-9a3f-85046c909b00.png" width="30%" />
</p>

<p align="center">
<img src="https://user-images.githubusercontent.com/23303023/90346864-6ccf4e00-e067-11ea-81b5-9558f106a363.png" width="25%" />
<img src="https://user-images.githubusercontent.com/23303023/90346808-14984c00-e067-11ea-9d29-2bcdfdc8e673.png" width="25%" />
<img src="https://user-images.githubusercontent.com/23303023/90346806-1235f200-e067-11ea-88ce-df3d357eb0d8.png" width="25%" />
</p>



## 실행 영상
> 매물 등록 —> 매물 검색 시나리오

### 지도에 핀

<img src="https://user-images.githubusercontent.com/23303023/90241873-df251000-de66-11ea-9f13-137bfe483415.gif" width="30%" />

### 거래가 예측

> 추후 개발이 진행되어 영상을 새로 찍지 못했지만, 위 데모에서 아래와 같이 이미지 위에 옵션 박싱처리가 추가 되었다고 생각해주세요 :)

<img src="https://user-images.githubusercontent.com/23303023/90347053-cdab5600-e068-11ea-9008-33c6542b02d3.gif" width="20%" />
<img src="https://user-images.githubusercontent.com/23303023/90347072-efa4d880-e068-11ea-84c9-71e4204234d8.gif" width="20%" />
<img src="https://user-images.githubusercontent.com/23303023/90346987-48c03c80-e068-11ea-9405-6bdaf127ee2c.gif" width="20%" />



## UI 팀의 개발 과정

1. 매물 등록 페이지에 사진 첨부하는 뷰 추가
2. 사진을 가지고 `object detection API` 요청
3. 결과 값(인식된 사물들)을 보여줘서 옵션으로 제공할 품목을 선택하도록 추가  
3-1. 옵션으로 제공할 품목의 위치에 박싱처리 (by 기엽님)

<img src="https://user-images.githubusercontent.com/44656036/90239054-e7c71780-de61-11ea-9a16-74a6cabaa7ab.png" width="30%" />
<img src="https://user-images.githubusercontent.com/44656036/90239054-e7c71780-de61-11ea-9a16-74a6cabaa7ab.png" width="30%" />

### 매물 등록

<img src="https://user-images.githubusercontent.com/44656036/90239078-eeee2580-de61-11ea-8e07-7d7b2981f4ce.png" width="30%" />
<img src="https://user-images.githubusercontent.com/44656036/90239078-eeee2580-de61-11ea-8e07-7d7b2981f4ce.png" width="30%" />

### 챗봇을 이용한 매물 검색

<img src="https://user-images.githubusercontent.com/44656036/90239063-ea297180-de61-11ea-98a9-c2bb9a0287b7.png" width="30%" />
<img src="https://user-images.githubusercontent.com/44656036/90239063-ea297180-de61-11ea-98a9-c2bb9a0287b7.png" width="30%" />


### 매물 이미지 등록, 인식된 물체에서 원하는 옵션 선택

챗봇의 답장 메시지를 탭하면 상세 정보 보여줌

<img src="https://user-images.githubusercontent.com/44656036/90239083-f0b7e900-de61-11ea-9667-9d0cd4c21dfb.png" width="30%" />
<img src="https://user-images.githubusercontent.com/44656036/90239083-f0b7e900-de61-11ea-9667-9d0cd4c21dfb.png" width="30%" />


## Data 팀의 개발 과정

**[Using Create ML](https://medium.com/skafosai/using-create-ml-with-tabular-data-classification-and-regression-for-core-ml-and-ios-74e44f2121de) 참고**

### 1. 모델 제작

1. SpotLight - CreateML

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/b2aa2300-7f21-4276-9210-f793e7aa1c75/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/b2aa2300-7f21-4276-9210-f793e7aa1c75/Untitled.png)

2. Tabular Regressor 로 프로젝트 생성

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/a6bd945b-8bf1-455e-b7da-4bf61d1d92d8/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/a6bd945b-8bf1-455e-b7da-4bf61d1d92d8/Untitled.png)

3. Training Data에 학습시킬 csv 파일 설정

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/495d09e6-522d-4a34-8213-ceb104d198f9/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/495d09e6-522d-4a34-8213-ceb104d198f9/Untitled.png)

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/ea764c04-0125-4b40-aba3-871927576470/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/ea764c04-0125-4b40-aba3-871927576470/Untitled.png)

4. target을 sellPrice로 설정

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/3786dbc2-2018-4de7-b93d-2f96a47c5ee1/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/3786dbc2-2018-4de7-b93d-2f96a47c5ee1/Untitled.png)

5. Regression할 Feature 설정

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/f2a9be40-737b-4bbf-929f-8507688363ca/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/f2a9be40-737b-4bbf-929f-8507688363ca/Untitled.png)

6. Train

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/c455b96e-9ab6-4a21-ac48-f3583f1acaec/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/c455b96e-9ab6-4a21-ac48-f3583f1acaec/Untitled.png)

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/d147d3b7-408a-4a3b-a21c-ca46f7af569c/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/d147d3b7-408a-4a3b-a21c-ca46f7af569c/Untitled.png)

### 2. 프로그램 작동 과정

```
1. 사용자(판매자) 로부터 위의 요구사항을 입력 받는다.(면적, 계약연도, 층수, 준공일, 지역번호)
2. 교육된 모델이 예상 가격을 산출한다.
3. 사용자는 예상 가격을 참고해 최종 등록할 가격을 입력한다.

```

### 3. 기능 결과 화면

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/8ea88493-b68b-4b49-8e50-9138ea9ca429/img-1_2020-08-21__3.46.41.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/8ea88493-b68b-4b49-8e50-9138ea9ca429/img-1_2020-08-21__3.46.41.png)

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/7ab71ac8-f8c2-4ae6-8dff-7bcabe6ccc42/img-1_2020-08-21__3.46.47.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/7ab71ac8-f8c2-4ae6-8dff-7bcabe6ccc42/img-1_2020-08-21__3.46.47.png)

(면적, 계약연도, 층수, 준공일, 지역번호)를 통해 아파트 가격 예측에 성공하였다.

```swift
let LocationCode: [String:Int] = [“강남구“:1,
                 “강동구“:2,
                 “강북구“:3,
                 “강서구“:4,
                 “관악구“:5,
                 “광진구“:6,
                 “구로구“:7,
                 “금천구“:8,
                 “노원구“:9,
                 “도봉구“:10,
                 “동대문구“:11,
                 “동작구“:12,
                 “마포구“:13,
                 “서대문구“:14,
                 “서초구“:15,
                 “성동구“:16,
                 “성북구“:17,
                 “송파구“:18,
                 “양천구“:19,
                 “영등포구“:20,
                 “용산구“:21,
                 “은평구“:22,
                 “종로구“:23,
                 “중구“:24,
                 “중랑구“:25]

```
