# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 프로젝트 개요

[CareerFoundry UI 용어집](https://careerfoundry.com/en/blog/ui-design/ui-element-glossary/)의 32가지 UI 요소와 공통 레이어 컴포넌트를 미리 보고, HTML/CSS/JS 소스를 복사해 다른 사이트에 붙여 넣을 수 있게 하는 한국어 컴포넌트 페이지.

**현재 상태**: 구현은 루트의 `ui-kit-playground.html` 한 파일이다(빌드 없음). 컴포넌트는 `COMPONENTS` 배열에, Lucide 아이콘 경로는 `ICONS`에 추가한다. `docs/resources/`는 참고용 HTML이다. 아래 "요구사항"은 확정된 내용이고, "설계 방침"은 참고 자료를 분석해 정한 초기 방향이므로 구현하면서 바뀌면 이 문서도 고친다.

## 명령어

빌드, 린트, 테스트 도구와 `package.json`이 없다. 참고 HTML은 모두 단독 실행 파일이라 바로 열면 된다.

```bash
open ui-kit-playground.html                    # 구현 페이지 열기
open docs/resources/component-portfolio.html   # 브라우저로 직접 열기
python3 -m http.server 8000                    # 로컬 서버로 확인 (프로젝트 루트에서)
```

## 요구사항

- **좌측**: UI 요소 32개와 공통 레이어 컴포넌트 목록. 레이어는 경고, 확인, 알림, 토스트, 스낵바, 바텀 시트를 반드시 포함하고 사이트에 필요한 것을 더한다.
- **우측**: 선택한 컴포넌트의 이름, 정의와 설명. 그 아래에 미리보기 / HTML / CSS / JS 탭.
- **코드 탭**: 구문 하이라이트와 소스별 복사 버튼. JS는 있는 컴포넌트에만 해당한다.
- **복사한 코드는 그대로 동작해야 한다**: HTML, CSS, JS를 붙여 넣었을 때 이 페이지의 스타일이나 전역 함수에 기대지 않아야 한다.

## 설계 방침

- **데이터와 화면 분리**: 컴포넌트는 `{ 식별자, 영문명, 한글명, 분류, 설명, html, css, js }` 데이터로 두고, 렌더러 하나가 목록, 상세, 탭을 그린다. 컴포넌트 추가가 데이터 추가로 끝나야 한다.
- **소스는 하나만**: 미리보기, 코드 탭, 복사가 모두 같은 `html`/`css`/`js` 문자열을 쓴다. 미리보기용 코드를 따로 두면 화면과 복사 결과가 어긋난다.
- **미리보기는 iframe `srcdoc`으로 격리**: 컴포넌트끼리 클래스명, id, 전역 변수가 충돌하지 않고, 모달이나 토스트의 `position: fixed`도 미리보기 안에 머문다. `srcdoc`은 속성 문자열이 아니라 프로퍼티로 할당한다.
- **JS 문자열 안의 `</script>`**: 인라인 스크립트에 그대로 쓰면 바깥 스크립트가 끊기므로 `<\/script>`로 쓴다. `</body>`, `</head>`, `</html>`도 `<\/body>`처럼 쓴다. VS Code Live Server가 `</body>`를 찾아 코드를 끼워 넣기 때문에 파일 전체에 한 번만 있어야 한다. 확인은 `file://`뿐 아니라 Live Server로도 한다.
- **복사 실패 대비**: `navigator.clipboard`가 막힌 환경을 위해 `execCommand('copy')` 대체 경로를 둔다.

## 참고 자료 (`docs/resources/`)

요청 원문에는 `docs/resource/`로 적혀 있지만 실제 경로는 `docs/resources/`다. 원본 자료이므로 수정하지 않는다.

| 파일 | 가져올 것 | 주의할 점 |
|---|---|---|
| `component-portfolio.html` | **기본 구조**. 좌측 분류 목록, 우측 상세와 탭, 데이터 배열, `buildSrcdoc()` | 하이라이트와 복사 대체 경로 없음 |
| `ui-elements-demo.html` | 가장 완성도 높은 동작. Prism 하이라이트, 검색, 해시 라우팅, 미리보기 너비 전환, 탭 키보드 조작, "단일 HTML로 복사" | 소스를 `<script type="text/plain" data-el data-part>` 블록에 보관. Prism은 CDN에서 로드 |
| `ui-components-32-catalog.html` | 컴포넌트별 `usecase`, `feature` 설명, 검색과 필터 | 미리보기를 페이지에 직접 넣어 격리되지 않고, CSS가 `#components-style`과 데이터에 중복됨 |
| `ui-component.html` | Lucide 아이콘 사용 예 | Tailwind CDN에 의존하고 JS 탭이 없어, 코드를 그대로 가져오면 독립적으로 동작하지 않음 |
| `alert-ui-showcase.html` | 레이어 컴포넌트의 동작과 표현 (토스트, 배너, 인라인, 슬라이드오버, 팝오버, 전체 화면 등) | 확인 모달과 바텀 시트는 없음. `demos.*.fire()` 전역 호출 구조라 독립 소스로 다시 작성해야 함 |
| `label-chip-system.html` | 칩과 배지의 색상, 크기, 상태 변형 (Tag 등에 활용) | 별도 프로젝트(Tika)의 디자인 토큰 |

## 디자인 기준

`Prompt.md`는 같은 주제로 앞서 진행한 작업의 프롬프트 기록이다. 할 일 목록이 아니므로 적힌 작업을 임의로 실행하지 않는다. 다만 거기 남은 디자인 피드백은 따른다.

- 밝은 배경에 검정 계열 글자. AI가 만든 듯한 전형적인 디자인, 색상, 폰트, 아이콘은 피한다.
- 좌측 메뉴의 선택 상태에 테두리 색, 둥근 모서리, 배경색 채우기를 쓰지 않는다. (참고 HTML은 대부분 이를 어기므로 그대로 옮기지 않는다.)
- 아코디언은 펼치기 전후의 너비가 같아야 한다.
- 이모지 대신 [Lucide](https://lucide.dev) 아이콘으로 통일한다. 참고 HTML의 이모지도 바꿔서 옮긴다.

## 강제 디자인 규칙 — anti-ai-slop

[.claude/rules/anti-ai-slop.md](.claude/rules/anti-ai-slop.md)는 이 저장소의 모든 이미지·HTML·SVG·슬라이드 생성에 적용되는 **강제 규칙**이며 기본 동작을 override한다. 요지:

- **금지**: 그라데이션 일체, 색 들어간 그림자·글로우·`blur≥20px`, backdrop-filter 글래스모피즘, hover/load 시 transform·fade·키프레임 장식 모션, 배경 워터마크/그리드/광선, 카드 상단 컬러 액센트 바, 이모지 불릿, 마케팅 상투어.
- **강제**: 무채색 베이스 + 액센트 1색(색은 의미에만), 그림자는 중성 회색 1단계(`0 1px 2px rgba(0,0,0,.06)`)만, 구획은 `1px solid border`+여백으로, `border-radius` 0~8px, 위계는 크기·굵기·여백·정렬로, 폰트는 기본값(Inter/Roboto/Arial/system) 수렴 금지하고 목적에 맞게 의도적으로 고르고 이유를 한 줄 밝힘.

**주의**: `alert-ui-showcase.html`과 카탈로그 일부(헤더 숫자·카드 이미지의 `linear-gradient`)는 이 규칙 이전 자료라 위반 요소가 있다. 동작·구조는 참고하되 **비주얼은 규칙에 맞게 다시 작성**한다. 출력 전 `anti-ai-slop.md`의 자가 점검 체크리스트(그라데이션/컬러 그림자/장식 모션/배경 장식 등)를 통과시킨다.

## 프롬프트 기록 훅

`.claude/settings.local.json`에 **Stop 훅**이 걸려 있어, 세션 종료 시 `extract-my-prompts.sh`가 이 폴더의 Claude Code 세션에서 사용자가 입력한 프롬프트만 뽑아 [Prompt.md](Prompt.md)에 append한다. `settings.local.json`은 개인/머신 전용이라 `.gitignore` 처리돼 있다(커밋되지 않음).