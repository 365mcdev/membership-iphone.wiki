
## 시동

- 앱 시동 시에 start-iphone.php 다운로드. 실패하면 네트워크 에러로 종료.
- 버전검사 실패하면 앱스토어로 이동
- introImage 다운로드하고 완료되면 표시. 만약 실패하면 기본 이미지 표시. introWait 만큼 기다림.
- menu 및 banner 이미지 다운로드 시작. 메뉴이미지 다운로드 실패하면 텍스트 표시하고, 배너이미지 다운로드 실패하면 표시 안함.
- 푸시 등록 쓰레드 시작
- 사이드바 렌더링 완료되면 인트로 종료.

start-iphone.php 의 예시

    {
      appVersion: "1.0.0", // 앱 최신버전. 업데이트 검사 시 사용.
      
      introImage: "intro.jpg", // 인트로 이미지 url
      introWait: 3, // 인트로 표시 후, 최소 3초를 표시.
      
      menu: [
        {
          text: "365mc소개",
          image: "", // 만약 url이 있으면 텍스트를 대체
          children: [
            {
              text: "병원소개", 
              link: "intro/hospital.html"
            },
            ...
          ]
        }, 
        ...
      ], 
      
      banner: [ // 사이드바에 삽입되는 배너. top, bottom 등의 위치명이 미리 약속되어 있다.
        {
          position: "bottom", // 메뉴 하단에 배너 삽입. bottom 이 여러개일 경우, 순서대로 표시.
          image: "",
          link: ""
        }, 
        ...
      ]
      
    }

  
## webview 에서 app 으로 호출하는 메소드들

**login**(name)
- 사이드바에 고객명name이 표시되고, 로그인 버튼 대신 로그아웃 버튼이 표시된다.

**logout**()
- 로그아웃

**focusMenu**(depth1, depth2, ...)
- 현재 페이지의 메뉴위치를 사이드바에서 강조표시할수 있도록.
- depth1 = false 이면 전부 해제

## 웹뷰 로드 이벤트

**forcepopup**
- 주소 문자열에 forcepopup 단어가 있으면 웹뷰가 아니라 브라우저로 연다.

**sns**
- 기본적인 소셜미디어 어플들의 실행 및 설치안내 지원
- 카톡, 페이스북, 트위터

## 웹뷰 기타

**헤더**
- 웹뷰는 HTTP REQUEST 시, 헤더에 아래 정보를 포함한다. 
- client-name: 365mc-membership-iphone
- client-version: 1.0.0

## 권한

- 소리 재생 : 과거 365mc 아이패드 어플의 경우, 웹뷰 내에서 유튜브 재생 시, 소리 안나오는 문제 있었음.
- 위치 정보
- 갤러리 접근: 웹뷰에서 HTML 이용하여 파일 업로드 할건데, 이 경우에도 권한 필요한지 모르겠음.

## 푸시 등록 및 형식

- 신규 푸시 키 발급시에만 서버와 통신한다. add-push.php
- 형식은..

