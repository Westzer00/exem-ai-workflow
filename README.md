# EXEM | AI 워크플로우·LOOP 백엔드 개선

**2026.07–2026.10 · EXEM × ASAC · 5인 기업연계 프로젝트**

공공기관의 피싱 공동대응을 지원하는 PHISIGHT 서비스 개발에 참여했습니다. 기존 AI 워크플로우의 반복 실행 구조를 분석하고, 회차별 결과를 다음 회차에 전달할 수 있도록 LOOP 백엔드를 개선했습니다.

[![Backend & UI tests](https://github.com/Westzer00/exem-ai-workflow/actions/workflows/python-tests.yml/badge.svg?branch=main)](https://github.com/Westzer00/exem-ai-workflow/actions/workflows/python-tests.yml)

[핵심 코드](backend/loop_demo/engine.py) · [실행 예제](backend/examples/run_demo.py) · [개발 과정](docs/development-review.md) · [개인 기여](docs/contribution.md)

## 핵심 성과

| LOOP 백엔드 개선 | STT 품질 검수 | PHISIGHT UI |
| :---: | :---: | :---: |
| **AIG-8496~8499** | **Gold 398건 단독 구축** | **2인 상세 화면 공동 개발** |
| 입출력 바인딩·회차별 결과 전달·종료 조건 구현 | 원본 음성 511건 검수 대상, 오류 의심 구간 5,152개 선별 | 데이터 등록부터 결과 검수까지 사용자 흐름 설계 |

> 위 성과는 당시 기업연계 프로젝트의 담당 범위입니다. 이 저장소의 Python 엔진·HTTP API·웹 화면은 회사 원본이 아니라, 핵심 동작을 합성 데이터로 재구성한 독립 실행 예제입니다.

## 프로젝트 화면

| 팀 최종 발표 — 데이터 현황 | 팀 최종 발표 — 사람 검토(HITL) |
| :---: | :---: |
| ![PHISIGHT 데이터 현황 UI](assets/phisight-ui-overview.webp) | ![PHISIGHT 검수 UI](assets/phisight-human-review.webp) |
| 데이터 등록 및 분석 현황 | 검수 결과와 판정 근거 확인 |

*팀 최종 발표 37·40페이지 화면. 검수 예시 문장은 비식별화했습니다. UI 구현과 실제 분석 엔진 연결은 별개이며, 당시 연결 검증은 인증서 문제로 완료되지 않았습니다.* [화면 개발 범위](docs/ui-participation.md)

## 01. 무엇을 개선했나

기존 LOOP는 여러 내부 노드를 반복하면서 대표 결과 하나를 중심으로 값을 전달했습니다. 따라서 초안, 검수 결과, 근거 등 각각의 출력을 다음 회차에서 활용하기 어려웠습니다.

| 기존 구조 | 개선한 구조 |
| --- | --- |
| 대표 결과 중심 전달 | 내부 노드 결과별 출력 별칭 지정 |
| 필요한 이전 회차 값을 참조하기 어려움 | 직전 성공 회차의 출력을 다음 회차에 전달 |
| 반복 결과의 활용 범위 제한 | 회차별 기록과 최종 결과 보관 |
| 반복 횟수 중심 | 지정 출력값을 활용한 종료 조건 |

### 처리 구조

```mermaid
flowchart LR
    A["공통 입력"] --> B["LOOP 내부 그래프"]
    B --> C["출력별 바인딩"]
    C --> D["회차 결과 저장"]
    D --> E{"종료 조건 충족?"}
    E -->|아니오| F["이전 회차 결과 전달"]
    F --> B
    E -->|예| G["최종 결과"]
```

사내 개발 과정에서는 잘못된 참조, 하위 노드 실패, 중첩 데이터 변경 방지 및 기존 기능 호환을 함께 고려했습니다. 요구사항을 나누어 Python 백엔드와 테스트를 작성하고 PR 및 코드 리뷰를 진행했습니다. 새 설정 UI 연동과 운영 배포 완료를 주장하지 않습니다.

[LOOP 개선 상세](docs/loop-improvement.md) · [사내 개발 기록 요약](docs/development-review.md)

## 02. 공개 코드에서 확인하는 구현

| 구현 항목 | 코드 |
| --- | --- |
| 반복 실행 및 종료 조건 | [LoopEngine.execute · StopRule](backend/loop_demo/engine.py) |
| 입출력 경로 해석 및 별칭 | [bindings.py](backend/loop_demo/bindings.py) |
| 회차 기록 및 최종 출력 | [LoopConfig · RoundContext · LoopResult](backend/loop_demo/engine.py) |
| 로컬 HTTP API | [server.py](backend/server.py) |
| 브라우저 결과 표시 | [app.js](ui-demo/app.js) |
| 정상·예외·HTTP 계약 검증 | [backend/tests](backend/tests/) |
| 브라우저 폼·API·결과 E2E | [test_browser_ui.py](e2e/test_browser_ui.py) |

## 03. 직접 실행

저장소 루트에서 Python 예제를 실행합니다.

```bash
python -m pip install pytest
python -m pytest -q backend/tests/
python -m backend.examples.run_demo
```

기본 합성 예제는 두 회차를 실행한 뒤 종료하며, 다음 회차가 이전 회차의 초안을 받아 수정하는 것을 확인할 수 있습니다.

| 회차 | draft | score | approved |
| --- | --- | ---: | :---: |
| 1 | Draft: synthetic request | 0.4 | false |
| 2 | Draft: synthetic request [revised] | 0.8 | true |

```json
{"stop_reason": "condition_met"}
```

*위 출력은 합성 노드의 독립 예제 실행 결과이며, 모델 성능이나 실제 운영 환경의 승인률이 아닙니다.*

### 웹 실행 예제

```bash
python -m backend.server --port 8080
```

브라우저에서 http://127.0.0.1:8080 를 열어 로컬 API와 실행 결과를 확인합니다. 이 화면은 PHISIGHT 원본 UI가 아닌 LOOP 설명용 웹 예제입니다.

브라우저 E2E까지 실행하려면 별도로 Playwright와 Chromium이 필요합니다.

```bash
python -m pip install playwright
python -m playwright install chromium
python -m pytest -q e2e/
```

## 04. 팀 서비스 개발과 개인 기여

| 영역 | 담당 범위 |
| --- | --- |
| LOOP 실행 구조 | Python 백엔드 구현·예외 테스트·PR 및 코드 리뷰 |
| STT 검수 | 실제 음성 처리·오류 선별·화자 정렬·검수 UI 및 Gold 데이터셋 구축. [STT 프로젝트](https://github.com/Westzer00/voice-phishing-stt-qc-pipeline) |
| 워크플로우 | 유사사례 검색·유형 분류·생성·검수 기능 공동 개발 |
| 서비스 UI | 초기 사용자 흐름 설계, 상세 UI 공동 개발 |

팀 워크플로우에서는 유사도가 높은 검색 결과도 부적절한 근거일 수 있다는 문제를 확인해 검색 결과 검증, 생성 계획, 생성 및 두 차례 검증을 분리했습니다. [팀 워크플로우 상세](docs/team-workflow.md)

**프로젝트 기술:** Python · RAG/LLM 워크플로우 · Git/PR · pytest · 서비스 UI  
**공개 예제:** Python · HTTPServer · JavaScript · HTML/CSS · pytest · Playwright · GitHub Actions

## 자료 및 검증 범위

- [개인 기여와 팀 성과](docs/contribution.md) · [개발 과정](docs/development-review.md) · [LOOP 설계](docs/loop-improvement.md)
- [팀 UI 구현 상태](docs/ui-participation.md) · [워크플로우 상세](docs/team-workflow.md) · [공개 기준](docs/release-scope.md)
- 기업 원본 코드, 통화 및 문자 데이터, 협력 기관명, 내부 주소, 프롬프트와 PR 원문을 제외했습니다.
- GitHub Actions는 공개 예제의 Python 코드, 로컬 HTTP API, 브라우저 표시 및 예외 처리를 검증합니다. 사내 제품의 통합 검증 결과가 아닙니다.
