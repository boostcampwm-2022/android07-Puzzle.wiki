<details>
<summary><h1>1주차</summary>

<details>
<summary>2022/11/08</summary>

- [기능적 요구사항 명세 작성](https://docs.google.com/spreadsheets/d/1BXd6-6DEcr9Y2j6JVQM8K2Y73hd_DItNaj21ODuhcqw/edit#gid=0)
- [피그마 와이어프레임 작성](https://www.figma.com/file/1VLBYeqsFshhYX5wWXPIaZ/%EA%B8%B0%ED%9A%8D?node-id=32%3A2)
   - 다른 사람 갤러리
   - <img width="300" alt="스크린샷 2022-10-12 오후 9 07 52" src="https://user-images.githubusercontent.com/76417969/200509897-de7785f0-bf20-416c-8439-696a63c72878.png">

   - 홈화면
   - <img width="300" alt="스크린샷 2022-10-12 오후 9 07 52" src="https://user-images.githubusercontent.com/76417969/200510055-a70f7bae-fc0b-4b68-9ead-dea37c800222.png">
</div>
</details>

<details>
<summary>2022/11/09</summary>

- 전반적인 이야기

   - 매인 컬러를 어떻게 정할지
      - 머터리얼 컬러?
      - 변경가능 -> 추후에 결정

   - 피그마에서 와이퍼프레임 검토하며 조금씩 수정
      - 영상에서 댓글, 좋아요 버튼의 위치
      - 위치 권한을 언제 얻어오는가

   - 와이어프레임 좀 더 자세히 작성
      - 와이어프레임에 색 넣기
      - 자세한 Ui는 나중에 결정
      - 온반처럼 텍스트 스타일 같은건 미리 결정

   - 기능 리스트에 얼마나 걸리나 적자
      - 피쳐리스트 완성이후에 작성

- 오늘 할 일
   - UI쪽 텍스트 스타일 지정
   - 비기능적 분석
   - 위 두개가 끝나면 피쳐리스트까지

</div>
</details>

<details>
<summary>2022/11/10</summary>

- 스크럼 내용
  - 홈 화면 이슈 

    홈 화면에 중요한 기능이 있진 않다. 하지만 사용 연령대가 비교적 높을 것이기 때문에 골프 디자인이 들어가는 것이 더 좋을 것이라 생각하여 홈 화면을 남기기로 함.

  - [기술적 도전거리](https://github.com/boostcampwm-2022/android07-Puzzle/issues/7)
    - 페이징 처리
    - 아키텍처 및 객체지향 중시
    - 동영상 라이브러리 선택(Media or Exo)
    - 동영상 컨트롤러 커스터마이징
    - 영상 수정/삭제 기능 추가?
    - 서버가 없는데 어떻게 랜덤으로 영상을 가져와서 보여줄 것인지?
    - 네트워크 연결 상태 관리하는 클래스 분리
    - 골프와 관련된 커스텀 뷰 애니메이션  

- 오늘 할 일
   - 기술 명세서 작성 마무리
   - 개발 일정 및 우선 순위 결정
   - (Gantt 차트 작성)

</div>
</details>

<details>
<summary>2022/11/11</summary>

- 스크럼 내용
  - [기획&설계 공유 문서 점검](https://spark-tomato-1b2.notion.site/bdd3b6bb10d84a039199a7a519033c14) 
  - [간트 차트 점검](https://docs.google.com/spreadsheets/d/1BXd6-6DEcr9Y2j6JVQM8K2Y73hd_DItNaj21ODuhcqw/edit#gid=1782495488)
  - 마이 페이지 화면 회의
  - 대표 색상 어떤 걸로 할것인지

- 오늘 할 일
   - 기획&설계 공유
   - 멘토님 만남
   - 멘토님 피드백 바탕으로 추가 회의

</div>
</details>

</div>
</details>

<details>
<summary><h1>2주차</summary>
<details>
<summary>2022/11/15</summary>

- 스크럼 내용
  - 어제 한 내용 공유

재완님
1. 앱 구조 작성 및 개선
2. 클린 아키텍처 정의에 따라 유스케이스와 엔티티 정의
3. 작성한 구조를 바탕으로 개발 가능성 확인 및 서버에서 데이터를 어떻게 받아와야할지 의논

상호님
1. 네비게이션바 생성 및 그래프와 연결
2. 네비게이션바 아이콘, 글자색 조정

유란님
1. 앱 테마 색상 지정
2. Dimen, theme에 값 배정
3. 그라데이션 백그라운드 생성

근성님
1. 스플래시 화면 생성

주원님
1. 파이어베이스 구조 생성 및 연결
2. 파이어베이스 테스트

- 오늘 할 일
1. 촬영 화면 개발
2. 홈화면 개발
3. 로그인 화면 개발
4. 스플래시 버그 수정
</div>
</details>


<details>
<summary>2022/11/16</summary>

- 스크럼 내용
  - 어제 한 내용 공유

주원님
1. 로그인 액티비티
2. 액티비티 스플래시 화면
3/ 로그인 저장

상호님
1. 네비게이션 작업 마무리
2. 동영상 추가 버튼 누를시 바텀시트가 나타서 촬영, 업로드 선택가능
3. 동영상 20초 넘을시 임시로 업로드막음


재완님
1. 모델부분 설계
2. 피쳐리스트에서 유스케이스의 대상이 되는 것들 체크

근성님
1. 카메라 작업
2. 녹화된 영상 캐시에 저장

유란님
1. 홈프래그먼트 디자인
2. 환영문구 랜덤으로 출력
3. 일러스트레이션 추가


- 오늘 할 일
1. 추가버튼 누를시 홈으로 이동하는 버그 수정
2. 영상 압축 방법 찾기
3. 촬영후 화면 개발
4. 날씨 API 연동
5. 상황에 따라 피쳐 개발
</div>
</details>

<details>
<summary>2022/11/17</summary>

+ 재완님
1. 다른 분들의 PR코드리뷰하며 approve 
2. 작성한 구조를 바탕으로 코드 작성

오늘 할일
1. 유스케이스 내부 코드 작성

+ 상호님
1. 네비게이션 버그 수정
2. 컨플릭트 수정
3. 네비게이션 바텀 시트 작업

오늘 할일
1. 촬영 후 화면 작업

+ 주원님
1. Firestore 정렬된 데이터 요청 구현
2. Firestore runQuery function 작업

오늘 할일
1. firestore작업 마무리 후 storage작업

+ 근성님
1. 카메라 화질 테스트
2. 스플래시 수정 시도

오늘 할일
1. 리사이클러뷰 작업
2. 상호님과 함께 카메라 뷰 연결

+ 유란님
1. 날씨 API를 통해 날씨 받아오기

오늘 할일
1. 날씨 API 오류 수정
</div>
</details>

<details>
<summary>2022/11/18-데모</summary>

https://user-images.githubusercontent.com/76468787/202676488-1418dc6a-9e53-449b-b926-3c7a40a3c6e9.mp4

[Puzzle.pptx](https://github.com/boostcampwm-2022/android07-Puzzle/files/10040304/Puzzle.pptx)

</div>
</details>

</div>
</details>

<details>
<summary><h1>3주차</summary>

<details>
<summary>2022/11/17</summary>

**어제 한 일**

재완
- 마이페이지 UI 구현

주원
- Firebase 데이터를 끊어서 가져올 수 있는 기능 구현
- Firebase에 접근할 수 있는 인터페이스 구현

상호
- 동영상 업로드에서 영상 처리하는 기능 작업중

근성
- 나의 갤러리 UI 구현 후 MockData와 연결
- 나의 갤러리 검색 기능 구현

유란
- 하드코딩된 문자열을 리소스 파일로 분리
- 날짜를 날짜 형식에 맞게 출력하는 바인딩 리소스 구현

**오늘 계획**

재완
- 마이페이지 UI 일부 수정하기
- 마이페이지 기능 마저 구현하기

주원
- Firebase 서버 정리
- 상세 플레이 화면 시작하기

상호
- 동영상 업로드 로컬 기능 완성하기
- 동영상 업로드 기능 서버와 연결하기

근성
- 나의 갤러리 서버와 연결하기
- 다른 사람 갤러리 로컬 기능 구현하기

유란
- 여러 화면에서 사용되는 네트워크 에러 대응 기능 구현
- 여러 화면에서 사용되는 로딩 대응 기능 구현
</details>
</details>


