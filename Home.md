#  부st동산

## 참석자

1주 - 고세림, 박재현, 박성민, 류연수, 박지훈, 강민석, 남기범, 권지웅, 강병민, 문성주, 강병영, 김근수



### 소개합니다.

<img src="https://github.com/boostcamp-2020/relay_19/blob/master/image/r114.png" width = 500>
 
# UI 가이드 라인

[결과화면은 클릭해서 보세요](https://xd.adobe.com/view/2811b1b0-5e9a-4d2a-a3ce-566f177d4736-7d42/) 


## 핵심 기능

* A - 자연어 처리

  > 기존 부동산, 매물 검색은 조건을 일일히 다 달아줘야 하는 불편함이 있었다. 이를 자동화 할 수 있는 쳇봇을 개발하는 것이 해당 기능의 목적이다.

* B - 비전/영상 처리

  > 판매자가 업로드한 사진을 통해 가구 또는 사물을 추출하여 구매자에게 옵션으로 제공할 품목을 선택할 수 있도록 제공합니다.

* C - 테이블 값 데이터

  > 축적된 데이터를 분석해서 부동산 매물을 등록하려는 사람에게 가격을 추천해준다. 주변에 지하철이 생긴다던지, 시세가 크게 변동할 가능성이 있을 때 도움을 줄 수 있다.






## A. [자연어 처리] - [챗봇]

### 1. 기능 개발 목적

* 기존 부동산, 매물 검색은 조건을 일일히 다 달아줘야 하는 불편함이 있었다. 이를 자동화 할 수 있는 쳇봇을 개발하는 것이 해당 기능의 목적이다.

### 2. 기능 요구사항

``` 
> Key words
   위치, 매물종류(아파트, 오피스텔), 거리, 가격, 집 형태(분리형, 복측형, 원룸형), 층수, 주차가능 등
   
> 사용자의 쿼리에 적합한 결과를 출력합니다
   Ex) 강남에서 가장 싼 오피스텔 알려줘 -> 강남구 *** 에 위치한 “Boost 오피스텔” 입니다. 가격은 0000원 입니다
   
> 사용자의 잘못된 쿼리에 대해서는 Guide line을 제시합니다
   Ex) 어디에 있는 어떤 매물이 궁금하세요?
   
> 쿼리의 형식이나 답변 형식은 (위치, 매물 종류, 가격) 을 최소로 포함한 어떤 형식이라도 상관없습니다.
```

### 3. 프로그램 작동 과정

``` 
1. 사용자로부터 쿼리 text를 입력받는다 (초기에 쳇봇 사용 가이드라인을 제시한다)
2. NLP를 이용하여 해당 text에서 매물 검색에 필요한 요소를 분리한다
3. 분리된 요소로 매물을 검색하고 그 결과를 사용자에게 출력한다
```

### 4. 기능 결과 화면
<img src="https://github.com/boostcamp-2020/relay_19/blob/master/image/A.png" width="300">
<img src="https://github.com/boostcamp-2020/relay_19/blob/master/image/A2.png" width="300">


### 5. ✅참고 자료✅

* Naver Cloud Platform Chatbot service: https://www.ncloud.com/product/aiService/chatbot
* 국토교통부 실거래가 공개시스탬: http://rtdown.molit.go.kr/
* 형태소 분석기 라이브러리: http://kkma.snu.ac.kr/documents/index.jsp
* Pytorch 기반 NLP opensource library: https://github.com/allenai/allennlp






## B. [비전/영상 처리] - [Object Detection을 활용한 집 안 가구 옵션 자동 입력]

### 1. 기능 개발 목적

```
판매자가 업로드한 사진을 통해 가구 또는 사물을 추출하여 구매자에게 옵션으로 제공할 품목을 편리하게 선택할 수 있도록 제공합니다.
```

### 2. 기능 요구사항

```dasdasdsdd
 > 가구들과 함께 찍힌 방 사진
```

### 3. 프로그램 작동 과정

``` 
1. 사용자가 사진을 업로드 한 것을 받아서 보여 준다.
2. object detection api 를 활용하여 사진 속에 있는 사물 (냉장고, 전자레인지, 침대 등)을 인식한다
3. 인식된 사물의 이름을 옵션 태그로 달아 준다
4. 집주인이 옵션 태그 여부를 삭제하거나 할 수 있다.
```
### 4. 기능 결과 화면

<img src="https://github.com/boostcamp-2020/relay_19/blob/master/image/B.png" width="300">
<img src="https://github.com/boostcamp-2020/relay_19/blob/master/image/B2.png" width="300">
<img src="https://github.com/boostcamp-2020/relay_19/blob/master/image/B3.png" width="300">
<img src="https://github.com/boostcamp-2020/relay_19/blob/master/image/B4.png" width="300">



### 5. ✅참고 자료✅

* 네이버 클라우드 플랫폼 Obejct Detection: [https://www.ncloud.com/product/aiService/objectDetection](https://www.ncloud.com/product/aiService/objectDetection)

  






## C. [테이블 값 데이터] - [거래가 예측 시스템]

### 1. 기능 개발 목적

```
> 축적된 데이터를 분석해서 부동산 매물을 등록하려는 사람에게 가격을 추천해준다.
> 주변에 지하철이 생긴다던지, 시세가 크게 변동할 가능성이 있을 때 도움을 줄 수 있다.
```

### 2. 기능 요구사항

```
> 매물을 부동산 중개 서비스에 등록하려는 사람
> 매물을 올리려는 입장에서 시세를 알아보려는 노력을 줄일 수 있다.
```

### 3. 프로그램 작동 과정

```
1. 사용자(판매자) 로부터 위의 요구사항을 입력 받는다.
2. 교육된 모델이 예상 가격을 산출한다.
3. 사용자는 예상 가격을 참고해 최종 등록할 가격을 입력한다.
```
### 4. 기능 결과 화면
<img src="https://github.com/boostcamp-2020/relay_19/blob/master/image/C.png" width="300">


### 5. ✅참고 자료✅

* 실거래가 시스템: http://rtdown.molit.go.kr/

* 아파트 실거래가 API: https://www.data.go.kr/tcs/dss/selectApiDataDetailView.do?publicDataPk=15057511
