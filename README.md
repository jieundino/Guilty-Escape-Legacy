# Guilty Escape

**10분 안에 사건의 진실을 밝혀라.**

Unity 기반 3D 1인칭 퍼즐·추리 방탈출 게임

![Unity](https://img.shields.io/badge/Unity-000000?style=flat-square&logo=unity&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=csharp&logoColor=white)
![Genre](https://img.shields.io/badge/Genre-Puzzle%20%26%20Mystery-555555?style=flat-square)
![Year](https://img.shields.io/badge/Development-2022-blue?style=flat-square)
![Status](https://img.shields.io/badge/Status-Legacy-lightgrey?style=flat-square)

---

## 01. Project Overview

**Guilty Escape**는 밀실 살인사건 현장을 배경으로, 제한 시간 안에 단서를 수집하고 사건의 진실을 밝혀 자신의 결백을 증명하는 3D 1인칭 퍼즐·추리 게임입니다.

플레이어는 저택 내부를 탐색하며 다양한 오브젝트를 조사하고, 미니게임을 해결하여 새로운 공간과 단서를 확보합니다. 수집한 정보를 바탕으로 사건을 추리하고 경찰의 질문에 답변하여 최종 엔딩에 도달합니다.

| 구분 | 내용 |
|---|---|
| 게임명 | Guilty Escape |
| 개발 시기 | 2022년 |
| 개발 형태 | 팀 프로젝트 |
| 장르 | Puzzle / Mystery / Escape Room |
| 플레이 방식 | Single Player |
| 카메라 시점 | First-Person |
| 개발 엔진 | Unity |
| 개발 언어 | C# |
| 제한 시간 | 10분 |

## 02. Synopsis

정신을 차려보니 낯선 저택에 쓰러져 있는 나.

눈앞에는 정체를 알 수 없는 시체가 놓여 있고, 기억은 희미하다.

떨어져 있는 휴대전화를 확인하자 이미 경찰에 신고된 상황이라는 사실을 알게 된다.

경찰이 도착하기까지 남은 시간은 단 10분.

저택 곳곳에 숨겨진 단서를 찾아 잃어버린 기억을 되살리고, 밀실 살인사건의 진실을 밝혀 자신의 결백을 증명해야 한다.

## 03. Core Gameplay

### Exploration & Investigation

- 1인칭 시점 기반의 3D 공간 탐색
- 저택 내부의 주요 오브젝트 조사
- 다잉메시지, 휴대전화, 주간 일정표, 일기장 등 사건 관련 단서 수집
- 수집한 정보를 바탕으로 등장인물과 사건의 관계 파악

### Puzzle & Mini Games

각 미니게임을 해결하여 새로운 공간에 진입하거나 사건 해결에 필요한 단서를 획득합니다.

| 미니게임 | 주요 콘텐츠 |
|---|---|
| Chess Puzzle | 흩어진 체스 말을 수집하여 체스판 완성 |
| Book Dodging | 제한 시간 동안 떨어지는 책 회피 |
| Bathtub Cleaning | 욕조 내부의 책을 제거하여 숨겨진 단서 발견 |
| Anagram Puzzle | 애너그램을 해결하여 사건의 핵심 정보 파악 |

### Time Attack

- 경찰이 도착하기 전까지 10분의 제한 시간 부여
- 공간 탐색, 단서 조사 및 퍼즐 해결을 제한 시간 내 진행
- 시간 제약을 통한 긴장감 형성

### Deduction & Ending

- 수집한 단서를 종합하여 사건의 진실 추리
- 경찰의 세 가지 질문에 대한 답변 선택
- 모든 질문에 정답을 선택하면 Clear
- 하나 이상의 오답이 존재하면 Game Over

## 04. Game Flow

게임 시작 → 저택 탐색 → 단서 수집 → 미니게임 해결 → 새로운 공간 해금 → 최종 단서 확보 → 경찰 심문 → 엔딩

## 05. Controls

| Key | Action |
|---|---|
| W / A / S / D | 이동 |
| Space | 점프 |
| Shift | 달리기 |
| G | 체스 말 획득 |
| B | 체스 말 내려놓기 |
| Mouse Click | 욕조 청소 미니게임 상호작용 |

## 06. Development Environment

| Category | Technology |
|---|---|
| Game Engine | Unity |
| Programming Language | C# |
| IDE | Visual Studio |
| Version Control | Git / GitHub |

## 07. How to Run

1. 해당 저장소를 Clone하거나 ZIP 파일로 다운로드합니다.
2. Unity Hub에서 Add Project를 선택합니다.
3. 다운로드한 프로젝트의 최상위 폴더를 선택합니다.
4. `ProjectSettings/ProjectVersion.txt`에 기록된 Unity 버전으로 프로젝트를 실행합니다.
5. 에셋 및 패키지 임포트가 완료되면 게임 Scene을 실행합니다.

Unity에서 자동으로 생성되는 Library, Logs 등의 캐시 및 임시 파일은 저장소에 포함하지 않습니다.

## 08. About This Repository

본 저장소는 2022년에 진행한 Guilty Escape 팀 프로젝트의 기존 버전을 보존하기 위한 Legacy Repository입니다.

원본 프로젝트의 게임 콘텐츠와 개발 결과물을 유지하며, 버전 관리에 불필요한 캐시 및 자동 생성 파일을 제외하여 보관합니다.

기존 프로젝트를 기반으로 별도의 개인 리메이크 프로젝트를 진행하며, 코드 구조 개선, 게임 시스템 리팩터링, 렌더링 및 메모리 최적화를 목표로 합니다.

## 09. Remake Project

기존 프로젝트의 기술적 한계를 분석하고, 개선 과정과 결과를 비교하기 위한 별도의 리메이크 프로젝트를 진행합니다.

- 기존 게임 시스템 및 코드 구조 분석
- Unity Profiler 기반 성능 병목 분석
- 메모리 및 렌더링 최적화
- 게임 플레이 시스템 리팩터링
- UI/UX 개선
- 최적화 전후 정량적 성능 비교

**Remake Repository:** [Guilty Escape Remake](https://github.com/jieundino/Unity-3d-game-remake)

---

Original Team Project · 2022

Guilty Escape — Legacy Version
