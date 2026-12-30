# 장소영 · SoYoung Jang

**소프트웨어 개발자 · 사업 운영자 · 공인중개사**

[English](./README.md) · [Dusty Draft GitHub](https://github.com/dusty-agent) · [LinkedIn](https://www.linkedin.com/in/thebestsoyoung/) · [이메일](mailto:theplaceyoung@gmail.com)

제가 운영하는 사업에 필요한 소프트웨어를 직접 만듭니다. [Dusty Draft](https://dustydraft.com/)에서는 부동산 뉴스와 공공기관 고시를 영상 브리핑으로 만들고, [Exotic Ordinary](https://exoticordinary.com/)에서는 고객이 주얼리를 디자인하고 공간에 어울리는 음악을 찾을 수 있는 도구를 개발합니다.

연세대학교에서 전기전자공학을 전공했습니다. 기업용 스토리지 시스템을 설계했고, 제조 현장에서는 통계적 공정관리 소프트웨어를 개발하고 공정 데이터에 머신러닝을 적용하는 방법을 연구했습니다. 2019년에는 [Exotic Ordinary](https://dustydraft.com/company)를 시작했습니다.

## 2026년 주요 프로젝트

### [AssetPicker](https://github.com/dusty-agent/assetpicker) · 부동산 정보 콘텐츠

**고시 제목이 같으면 같은 사업일까요?** ‘주택건설사업계획 승인’이라는 제목만으로는 어느 사업장인지 구별하기 어렵습니다. Development Update의 [공고 선별 기능](https://github.com/dusty-agent/assetpicker/blob/main/app/development/selector.py)은 먼저 출처와 고시번호, 제목을 확인합니다. 비슷한 공고에 사업명이나 위치 정보가 있으면 이 정보까지 비교해 중복 여부를 판단합니다.

- **[AP Daily](https://github.com/dusty-agent/assetpicker/tree/main/app/daily)**는 RSS로 수집한 기사를 내레이션이 있는 뉴스 영상으로 만듭니다. [자막 업로더](https://github.com/dusty-agent/assetpicker/blob/main/app/youtube/captions.py)는 19개 언어의 SRT 파일을 인식하고 YouTube에 이미 등록된 자막은 건너뜁니다.
- **[Market Reader](https://github.com/dusty-agent/market-reader-mvp)**는 환율과 대출금리를 짧은 영상으로 보여줍니다. [환율 수집기](https://github.com/dusty-agent/market-reader-mvp/blob/main/collectors.py)는 주말과 공휴일처럼 새 환율이 없는 날을 건너뛰고, 가장 최근에 고시된 두 시점의 환율을 비교합니다.

[YouTube에서 AssetPicker 보기](https://www.youtube.com/@assetpicker)

### [Exotic Ordinary](https://exoticordinary.com/studio) · 맞춤 주얼리 스튜디오

반지에는 밴드 스타일과 호수가, 목걸이에는 체인 종류와 길이가 필요합니다. 품목에 따라 질문이 달라지는 [디자인 양식](https://github.com/dusty-agent/exotic/blob/main/app/studio/page.tsx)을 만들었습니다. 고객은 선택한 내용을 주문서로 확인한 뒤 제작을 문의할 수 있습니다.

맞춤 장신구 디자인 기술을 개발해 2024년 10월 국내 특허를 출원했습니다. 2026년 5월에 출원 내용이 공개됐습니다. [공개공보 KR20260064202A](https://patents.google.com/patent/KR20260064202A/ko)

### [Exotic Lounge](https://exoticordinary.com/lounge) · 공간 음악 추천

장르보다 음악을 들을 장면이 먼저 떠오르는 사람을 위해 [음악 탐색 도구](https://github.com/dusty-agent/exotic/blob/main/public/lounge-finder/index.html)를 만들었습니다. ‘노을 질 무렵의 카페’처럼 공간과 시간대부터 고르고 날씨, 무드, 장르를 더할 수 있습니다. 선택한 조건을 모두 만족하는 음악이 없으면 일치하는 조건이 많은 순서로 추천합니다.

## 분야별 사용 기술

<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/python/python-original.svg" alt="Python" width="27" height="27"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/fastapi/fastapi-original.svg" alt="FastAPI" width="27" height="27"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/playwright/playwright-original.svg" alt="Playwright" width="27" height="27"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/typescript/typescript-original.svg" alt="TypeScript" width="27" height="27"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/nextjs/nextjs-original.svg" alt="Next.js" width="27" height="27"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/flutter/flutter-original.svg" alt="Flutter" width="27" height="27"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/dart/dart-original.svg" alt="Dart" width="27" height="27"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/spring/spring-original.svg" alt="Spring" width="27" height="27">

| 분야 | 기술과 적용 사례 |
| --- | --- |
| 데이터와 API | Python, FastAPI · [가상 데이터로 구현한 필지 이력 조회 API](https://github.com/dusty-agent/asset-provenance-api) |
| 미디어 자동화 | OpenAI Responses API, 음성 합성, Playwright, FFmpeg, YouTube Data API |
| 웹·앱 인터페이스 | TypeScript, Next.js, JavaScript, Flutter, Dart · [한국어·영어 전환 기능](https://github.com/theplaceyoung/draft-home/tree/main/lib) |
| 제조 시스템 | Spring Framework, 생산관리시스템(MES), 통계적 공정관리(SPC) |

제조 현장의 컴퓨터 비전 활용, 공공 기록과 부동산 데이터 분석에 관심이 있습니다. 비슷한 문제를 풀고 계신다면 [이메일로 연락해 주세요](mailto:theplaceyoung@gmail.com).
