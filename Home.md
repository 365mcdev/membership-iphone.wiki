
## iphone-start.php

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

    
- 앱 시동 시에 iphone-start.php 다운로드. 실패하면 네트워크 에러로 종료.
- 버전검사 실패하면 앱스토어로 이동
- introImage 다운로드하고 완료되면 표시. 만약 실패하면 기본 이미지 표시. introWait 만큼 기다림.
- menu 및 banner 이미지 다운로드 시작. 메뉴이미지 다운로드 실패하면 텍스트 표시하고, 배너이미지 다운로드 실패하면 표시 안함.
- 사이드바 렌더링 완료되면 인트로 종료.

  
    