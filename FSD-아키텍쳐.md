## 목차
* [FSD 구성요소](https://github.com/cyjoon68/Documents/wiki/FSD-%EC%95%84%ED%82%A4%ED%85%8D%EC%B3%90#fsd-%EA%B5%AC%EC%84%B1%EC%9A%94%EC%86%8C)
* [FSD 특징](https://github.com/cyjoon68/Documents/wiki/FSD-%EC%95%84%ED%82%A4%ED%85%8D%EC%B3%90#fsd-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-%ED%8A%B9%EC%A7%95)

FSD(Feature-Sliced Design) 아키텍처는 프론트엔드 애플리케이션의 개발에 유용한 아키텍처 패턴 중 하나로, 비즈니스 기능을 기준으로 애플리케이션을 슬라이스 단위로 나누어 관리하는 접근 방식입니다. 기존의 아키텍처와 달리 기능 단위로 코드를 나누어 애플리케이션의 확장성과 유지보수성이 크게 향상할 수 있습니다.

## FSD 구성요소
* [레이어(Layers)](https://github.com/cyjoon68/Documents/wiki/FSD-%EC%95%84%ED%82%A4%ED%85%8D%EC%B3%90#%EB%A0%88%EC%9D%B4%EC%96%B4)
* [슬라이스(Slices)](https://github.com/cyjoon68/Documents/wiki/FSD-%EC%95%84%ED%82%A4%ED%85%8D%EC%B3%90#%EC%8A%AC%EB%9D%BC%EC%9D%B4%EC%8A%A4)
* [세그먼트(Segments)](https://github.com/cyjoon68/Documents/wiki/FSD-%EC%95%84%ED%82%A4%ED%85%8D%EC%B3%90#%EC%84%B8%EA%B7%B8%EB%A8%BC%ED%8A%B8)

### 레이어
레이어는 FSD에서 최상위 디렉토리입니다. 레이어는 최대 7로 제한되어 있습니다.

* Apps: 애플리케이션 로직이 초기화되는 곳입니다. Provider, Router, Electron과 같이 애플리케이션 환경 설정과 관련된 파일이 Apps 레이어에 해당됩니다.
* Processes: 현재 사용하지 않는 레이어입니다. 주로 Step이 있는 페이지(Form Step)의 기능이 Processes 레이어에 해당됩니다.
* Pages: 각 라우터에 해당되는 페이지가 Pages 레이어에 해당됩니다.
* Widgets: 페이지에 사용되는 UI 컴포넌트입니다. Features, Entities, Shareds 모여있는 Container가 Widgets 레이어에 해당됩니다.
* Features: 애플리케이션 동작을 다루는 곳입니다. Event와 RESTful에서는 POST(생성), PUT(수정), DELETE(삭제)가 Features 레이어에 해당됩니다.
* Entities: 애플리케이션 데이터를 다루는 곳입니다. Store에서 가져온 데이터를 보여주거나 RESTful에서는 GET(읽기)가 Entities 레이어에 해당됩니다.
* Shareds: 재사용되는 컴포넌트 등을 다루는 곳입니다. 비지니스 슬라이스에 해당되지 않으면서 많이 사용되는 Button이나 Type, Util이 Shareds 레이어에 해당됩니다.

### 슬라이스
슬라이스는 레이어는 User, Auth, Post, Chat 등 비지니스 엔티티를 다룹니다.
<br />
<br />
![스크린샷 2025-01-17 오후 3 07 06](https://github.com/user-attachments/assets/327f391e-996a-4a1c-8683-ed3e6d21b3ae)
<br />

### 세그먼트
각 슬라이스는 세그먼트로 구성됩니다.
* api: Server와 통신하기 위한 코드들
* ui: 슬라이스의 ui 컴포넌트
* lib: 슬라이스 내의 보조 기능
* consts: 슬라이스에 필요한 상수
* model: 비지니스 로직, 상태와의 상호 작용하는 Action 및 Selector가 이에 해당

## FSD 아키텍처 특징

### 계층 구조
![image](https://github.com/user-attachments/assets/1d5a1121-4cb9-438c-91a7-7df6139ed8bf)

<br />

1. Apps: App은 Processes, Pages, Widgets, Features, Entities, Shareds를 참조(import)할 수 있습니다.
2. Processes: Processes는 Widgets, Features, Entities, Shareds를 참조할 수 있습니다.
3. Pages: Page는 Widgets, Features, Entities, Shareds를 참조할 수 있습니다.
4. Widgets: Widgets은 Features, Entities, Shareds를 참조할 수 있습니다.
5. Features: Features는 Entities, Shareds를 참조할 수 있습니다.
6. Entities: Entities는 Shareds를 참조할 수 있습니다.
7. Shareds: Shareds는 최하위 레이어로 다른 레이어를 참조할 수 없습니다.


### 공개 API
공개 API는 index.js 또는 index.ts 파일입니다. 이 파일을 통해 슬라이스 또는 세그먼트에서 필요한 기능만 외부로 추출(export)하고 불필요한 기능은 격리할 수 있습니다. 인덱스 파일은 진입점 역할을 합니다.
