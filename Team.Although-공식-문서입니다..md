Welcome to the Mandalart wiki!

Team.Although 공식 문서입니다.

## Team. Although

만다라트 기반 자기계발 커뮤니티 서비스를 개발하는 **although**팀입니다.

### About Although

- **member**
    - genie(신재욱) - 프로젝트 책임자, 회의 진행후 회의록 작성, 만다라트 스터디장
    - joy(김양하) - CMO(마케팅 책임자), 총무
    - judy(김정인) - SM(Scrum master), 회의 진행

- **goal**
    - Genie
        - 완성된 서비스를 만들어 배포하기
        - 웹 전반에 대한 프로그래밍 경험
    - Joy
        - 웹의 전반적인 개발 과정 경험
        - UX/UI에 대한 학습
    - Judy
        - 개발 프로세스 도입
        - 전반적인 웹 프로그래밍 경험
        - 추천 알고리즘 구현
    - Team
        - 완성된 서비스를 만들어 배포하자.
        - 프로젝트에 개발 방법론을 적용하자.
        - 전반적인 웹 개발 프로그래밍을 통해 프론트/벡앤드 역할을 이해하자.
        - 협업! 아자아자

### 협업

- **Scrum**
기업에서 사용하는 scrum의 모델을 모두 적용하기에는 어려움이 있어 이를 Although팀에 맞게 적용하기로함

- **Trello**


- **Slack**
## Project

- 프로젝트 소개
    - 만다라트
       : 세부목표와 구체적인 계획이 함께 어우러져 목표에 대해 더 심도있는 이해를 할 수 있도록 돕는 도구
        ⇒ 본질을 이해하고 목표를 달성할 수 있도록 도와주는 훌륭한 도구

    - 만다라트 작성 방법
        - 목표
        - 세부 목표
        - 구체적인 action plan

- 프로젝트 개발 목표 단계
    - 1단계 (2020년 1월 에코노베이션 최종발표)

        **핵심 기능 구현** (adobeXD prototype참고)

        - 로그인(SNS 로그인)
        - 만다라트 작성 페이지
        - 공유 기능
        - 만다라트 작성한 것을 pdf로 정리하기

    - 2단계(좋은 평가를 받는다면)
        - 추천 알고리즘 구현(python, 데이터 분석 등등)
        - 만다라트 형식의 다양성 확장
        - fork, clone 기능 추가

    - 3단계(만다라트 연금으로 발전 가능성이 생긴다면)
        - 블록체인을 기반으로 한 데이터 시장 노려보기(블록체인, 경영 지식)

## Development

- tool
    - front : React
    - backend : Node.js , mySQL(database)
    - sever framework : express

- 페이지별 구현 내용
    - login and join (joy)

        네이버, 카카오, 페이스북, 구글 API 사용

    - main feed (joy)
        - 나의 만다라트(my-mandalart)
        - 친구들의 만다라트(friend mandalart)
        - 주목받는 만다라트(popular mandalart)
        - 신규 만다라트(new mandalart)

    - add mandalart (judy)
        - data
            - 이름
            - 목표
            - 날짜
            - 알림주기
              :지속적인 홈페이지 방문을 유도하기 위해 알림을 보낸다.
            - 알림받을 이메일 주소
            - cover image

    - make mandalart (judy)
        - 우선 9 X 9 형식의 만다라트를 작성한다.
        - 이 부분에 대한 데이터베이스는 구조는 현재 고민중이다. (tyle.io 참고)

    - my-page (genie)
        - 블로그 형식으로 내가 작성한 만다라트들을 한눈에 볼 수 있다.
        - 프로필을 작성할 수 있다.

    - personal mandalart (genie)
        - 다른 사람들의 만다라트를 방문 할 수 있다.
        - 저장, 공유, 포그를 할 수 있다.
        - 댓글을 남기면서 소통 할 수 있다.(유튜브 참고)

- 기능 소개
    - pdf 변환 기능

        작성한 만다라트를 pdf로 변환하여 공유하거나 인쇄할 수 있다.

    - fork 기능
        - 마음에 드는 만다라트는 clone하여 fork하여 자신에 맞게 수정하면서 사용할 수 있다.

    - 색상 채우기
        - 목표의 성취 여부에 따라서 색상을 구분한다.
        - 목표의 중요성에 따라 색상을 구분한다.

## 만다라트 스터디

- 담당자 : Genie
- econo 사람들과 함께 진행하고 있음(완료)


### 서버

- 웹페이지를 배포할 때, AWS, HEROKU 등 클라우드 웹 호스팅 서비스를 활용하는 것이 아닌 동방 서버 사용하기로 결정

### 도메인 진행

- 이름 : mandalplan

