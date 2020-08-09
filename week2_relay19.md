# 2주차 기능 1 자연어 처리
> 참여 캠퍼들 : 윤병휘, 채훈기, 류연수, 강병민, 최광현, 손승열, 유원상, 강민석, 송민관, 장지석, 전재열, 남기범

![introduction](https://user-images.githubusercontent.com/31726630/89728394-01ceb780-da68-11ea-84ac-99724248f269.jpeg)

## 기능 1: 자연어 처리 챗봇
> 챗봇으로 검색하고자하는 매물의 정보를 입력 받아서, 입력 받은 스트링을 자연어 처리하여 데이터베이스에서 원하는 정보를 도출한다.

***

* 팀 분할
1. 자연어 처리 팀 : 자연어 처리 API 학습 및 URL 도출
2. UI 팀 : UI 디자인 및 오토 레이아웃
3. DB 구축 및 파싱 팀: API의 응답 결과를 파싱한 후에 DB에서 정보 찾기

***

## 동작 흐름
<img width="983" alt="판매자" src="https://user-images.githubusercontent.com/31726630/89731409-c4772380-da81-11ea-91c0-06a9d277ccd2.png">
<img width="983" alt="구매자" src="https://user-images.githubusercontent.com/31726630/89731410-c6d97d80-da81-11ea-95c5-46bd2fd75cde.png">
<img width="983" alt="DB" src="https://user-images.githubusercontent.com/31726630/89731412-c93bd780-da81-11ea-860c-43af8da98653.png">


## 실행 화면
<img src="https://user-images.githubusercontent.com/31726630/89727682-de087300-da61-11ea-826f-2ca996c926e3.png" width="200">
<img src="https://user-images.githubusercontent.com/31726630/89727690-f1b3d980-da61-11ea-9e8f-18b696378219.png" width="200">
<img src="https://user-images.githubusercontent.com/31726630/89727734-71da3f00-da62-11ea-8988-a7e7729801ed.png" width="200">
<img src="https://user-images.githubusercontent.com/31726630/89727738-83234b80-da62-11ea-8ca5-e7ebb7d0bebb.png" width="200">
<img src="https://user-images.githubusercontent.com/31726630/89728595-4a3aa500-da69-11ea-9cd6-fb7120180a9f.png" width="200">

## 실행 영상
https://www.youtube.com/watch?v=n3a8e_lffKY&feature=youtu.be 

***

## 자연어 처리 팀의 개발 과정
1. 네이버 클라우드 플랫폼 챗봇을 사용하려 했지만, NLP customizing이 불가능하여 모든 위치 키워드마다 답변을 우리가 일일이 정해줘야하 하는 문제점이 있었다. 예를 들어 강남역 근처에 있는 오피스텔을 찾아줘 라는 질문에 대해  nlp 성분 분석을 통해 강남역과 오프스텔을 위치 정보라는 것을 넘겨주면 그 키워드만 쿼리로 검색하여 원하는 결과를 자동 매칭할 수 있어야 하는데 ncp의 경우 nlp가 어떤식으로 이뤄지는지 알 수 없었다.
2. 그래서 네이버 클라우드 플랫폼 대신, GCP NLP를 사용하게 되었다. 
3. 문장의 성분 분석을 통해, 처리결과를 JSON으로 받아서 이 중에 위치정보와 가격정보를 도출했다. 

## UI 팀의 개발 과정
1. message Kit를 기반으로 UI 틀 생성
2. 각 화면 별 레이아웃 구성(매물 추가 화면, 매물 선택 시 화면 -> 2주차에 필요한 화면까지 구성, 구체적인 기능 x)
3. 오토 레이아웃 적용
4. 키보드가 컴포넌트를 가리기 때문에 textField를 작성할 때, view의 y축 값을 빼줌
5. 앱 아이콘 및 런치 스크린 제작 후 적용

## DB 구축 및 파싱 팀의 개발 과정
1. 1주차에 기획되어 있던 공공 API를 사용해야 했으나, 자연어 처리 후 도출 되는 토큰 값이 항상 일정하지 않아서 더미 데이터를 생성하기로 결정
2. 더미 데이터 생성을 JSON으로 할 것인지, DB를 구축할 것인지 논의 후, 앱에 자체적으로 DB를 연동해본 사람이 없어서 이번 기회에 배워보자는 의미로 sqlite3를 활용해 DB를 구축하기로 결정
3. 자연어 처리 팀에서 도출한 URL로 필요한 정보를 POST 형식으로 전송하여 응답결과를 JSON 형태로 받아서 처리했다. 

![intro2](https://user-images.githubusercontent.com/31726630/89728619-879f3280-da69-11ea-8451-af05d1fdf019.jpeg)

## 주의사항
2주차 자연어 처리 기능에 필요한 페이지는 기능 상 문제가 없이 작동하지만,
3주차 및 4주차에 필요한 페이지는 기능이 정상적으로 작동하지 않습니다.