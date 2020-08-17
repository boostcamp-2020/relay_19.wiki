# 3주차 기능 2 비전/영상 처리

> 참여 캠퍼들 : 조정래, 김승언, 고세림, 홍경표, 최철웅, 현기엽, 김근수, 박태희, 이지원, 조경환, 조기현, 홍동현

## 기능 2: Object Detection을 활용한 가구 옵션 자동 입력

> 판매자가 업로드한 사진을 통해 가구 또는 사물을 추출하여 구매자에게 옵션으로 제공할 품목을 편리하게 선택할 수 있도록 제공합니다.

### Contents

- [역할 설정](#역할-설정)
- [동작 흐름](#동작-흐름)
- [실행 화면](#실행-화면)
- [실행 영상](#실행-영상)
- 개발 과정
    - [UI 팀의 개발 과정](#ui-팀의-개발-과정)
    - [API 팀의 개발 과정](#api-팀의-개발-과정)
    - [DB 팀의 개발 과정](#db-팀의-개발-과정)
- [체크 포인트](#체크-포인트)
- [한줄평](https://github.com/boostcamp-2020/relay_19/wiki/week3_relay19#-한줄평)



---

###  역할 설정
1. **UI 팀** : 매물 등록 페이지에서 이미지 업로드 UI, API request, 매물 DB로 등록
2. **API 팀** : NCP Object Detection API 를 이용한 객체 판별
3. **DB 팀** : 옵션 기능 추가에 따른 테이블 수정

- 팀원 분배

저희는 철저하게 선착순으로 팀을 나누었습니다. 자신있는 분야를 선택하는 캠퍼들도, 처음 접해보거나 도전해보고 싶었던 분야로 선택한 캠퍼들도 있었습니다. 🥁 

*(DB 쪽 다뤄보고 싶었는데 오늘 많이 배웠습니다 😆 안 해본 분야라 진입장벽이 높았는데 이제 저도 할 수 있을 것 같아요 ~~~~~! -이 파트 작성자)*

1. **UI 팀** : 조기현 최철웅 홍경표 홍동현
2. **API 팀** : 김근수 김승언 이지원 조정래
3. **DB 팀** : 고세림 박태희 조경환 현기엽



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

### 실제 주소로 검색
<img src="https://user-images.githubusercontent.com/23303023/90241871-dd5b4c80-de66-11ea-9fec-3dd8825f63ec.gif" width="30%" />

### 강남구로 검색

<img src="https://user-images.githubusercontent.com/23303023/90241873-df251000-de66-11ea-9f13-137bfe483415.gif" width="30%" />

### 사물 인식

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



## API 팀의 개발 과정

**[Naver Cloud Platform Object Detection API](https://apidocs.ncloud.com/ko/ai-naver/object_detection/object/) 사용**

1. `nCloud Object Detection` 어플리케이션 등록
2. 객체 탐지 API 요청
    - 등록 과정에서 발급 받은 Client ID 및 Key 사용
    - `Alamofire`를 통한 HTTP Upload 요청 및 결과 저장 (JSON)

    <img width="206" alt="_2020-08-14__5 09 12" src="https://user-images.githubusercontent.com/23303023/90241010-33c78b80-de65-11ea-94dd-b88ab8b64576.png">

3. 결과데이터 가공
    - 중복 데이터 제거
    - `MappingTable` 을 통한 영문 → 한글 결과 변환
    - `detection_score` 를 이용해 thresholding 처리

## DB 팀의 개발 과정

1. 테이블 수정 : column 추가
    - 기존 sqlite 저장파일 boost.db → boost1.db로 변경
    - 이미지 파일의 이름을 TEXT로 저장하는 `ImageName`
    - 옵션 목록을 INTEGER로 저장하는 `FurnitureOptions`
2. 선택한 이미지를 로컬에 저장
    - 파일 경로가 매번 바뀌기 때문에, **이미지 파일 이름을 DB에 저장**
3. 옵션 목록 `bitset`으로 변환 → `Optionset`이용

```swift
struct FurnitureOptions: OptionSet {
    let rawValue: Int
    
    static let 의자    = FurnitureOptions(rawValue: 1 << 0)
    static let 쇼파  = FurnitureOptions(rawValue: 1 << 1)
    static let 침대   = FurnitureOptions(rawValue: 1 << 2)
    static let 식사테이블   = FurnitureOptions(rawValue: 1 << 3)
    static let TV모니터   = FurnitureOptions(rawValue: 1 << 4)
    static let 전자레인지   = FurnitureOptions(rawValue: 1 << 5)
    static let 오븐   = FurnitureOptions(rawValue: 1 << 6)
    static let 냉장고   = FurnitureOptions(rawValue: 1 << 7)
    static let `default` = FurnitureOptions(rawValue: 1 << 8)
    
    static let all: FurnitureOptions = [.의자, .쇼파, .침대, .식사테이블, .TV모니터, .TV모니터, .전자레인지, .오븐, .냉장고]
    
    static func makeOptions(set: Set<String>) -> FurnitureOptions {
        FurnitureOptions(set.map { string -> FurnitureOptions in
            switch string {
            case "의자":
                return .의자
            case "쇼파":
                return .쇼파
            case "침대":
                return .침대
            case "식사테이블":
                return .식사테이블
            case "TV모니터":
                return .TV모니터
            case "전자레인지":
                return .전자레인지
            case "오븐":
                return .오븐
            case "냉장고":
                return .냉장고
            default:
                return .default
            }
        })
    }
}
```

# 체크 포인트

✅ 매물 사진에 있는 가구들을 Detection 할 수 있는가?

✅ Detection 된 가구들을 출력하고 user로 하여금 선택 가능한가?

✅ 매물 Database에 가구 옵션들을 저장하고 불러올 수 있는가?

## 🎤 한줄평

조정래 - API팀 훈수코딩 재밌었습니다. UI팀 DB팀도 다들 너무 고생 많이 하셨어요 😝 👻

현기엽 - DB팀 함께해서 즐거웠습니다. 시간나면 박싱 꼭 해볼거에요.. UI팀, API팀도 고생 많으셨어요 🙂🌭

조기현 - 세 팀 모두 고생하셨구, 철웅님 가장 고생 많이 하신거 같아요!! 라이브 코딩 재밌게 봤습니다.

홍경표 - 국내 최고의 iOS 슈퍼루키 님들과 함께해서 재밌었습니다,,, 다들 꽃길만 걸으시길,,🌼

고세림 - 오늘도 역시나 넘 재밌었습니다 .. 앱에서 DB 다루는 거 배워갑니다 👍🏻 결과물 합치는 과정 너무 재밌었어요 ㅋㅋㅋㅋ 시연 리허설 꿀잼 . .. 오케이컷 ~~~~ 🎬

이지원 - 다들 수고 많으셨습니다! 'ㅅ')/ 마지막에 헤어밴드 쓰고 있어서 사진은 못 찍었네요 ㅎㅎ;; 뎨동뎨동

김근수 - 전날 술먹고 뇌정지 왔었는데 심폐소생술 해주셔서 감사해요🤩 (API 작성 할때 테스트 코드 남겨놔서 20분 날려 먹은 똥 죄송합니다.....💩)

최철웅 - 오늘도 역시 재밌었습니다. 이정도 팀워크면 멤버십도 문제 없겠어요 ^__^ 다들 멤버십에서 뵈어요 👋

홍동현 - 이렇게 많은 인원이 협업하는 건 처음이었는데 너무 즐거운 시간이었어요!!😁

박태희 - 덕분에 많은걸 배울 수 있었고, 팀원분들 덕분에 너무 재밌고 유익한 시간이었습니다!

김승언 - 저번주는 DB를 할 수 있었고, 이번주는 API에 대한 기능을 할 수 있었습니다😁 다들 고생하셨습니다😸