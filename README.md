<div align="center">

# 한봉진 · Han Bongjin

**서비스 구축 엔지니어** — Python · FastAPI · Cloudflare
이커머스 자동화 · AI/AX · 공공 인프라 관제

<sub>기획 → 데이터 모델 → API → 화면 → 배포 → 운영까지, 한 사람이 끝까지 맡는 실무형 FDE / 아키텍트</sub>

<br>

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-555555?style=flat-square&logo=nextdotjs&logoColor=white)

![Cloudflare Workers](https://img.shields.io/badge/Cloudflare%20Workers-F38020?style=flat-square&logo=cloudflareworkers&logoColor=white)
![Cloudflare D1](https://img.shields.io/badge/D1%20·%20KV%20·%20R2-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Claude](https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=anthropic&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)

</div>

> 업무 담당자가 손으로 반복하던 일을, 스스로 돌아가고 조용히 틀리지 않는 시스템으로 바꿉니다.
> 화려한 신기술보다 **운영 중에 설명할 수 있는 구조**를 먼저 만듭니다.

인프라 엔지니어로 13년, 서비스 개발·운영으로 3년을 일했습니다. 지금은 커머스 운영 자동화, AI 기반 업무 지원, 공공 인프라 관제 세 영역에서 설계와 구현을 직접 합니다. 대표 프로젝트 5종은 모두 기획부터 배포·운영까지 단독으로 맡았고, 지금도 운영 중입니다.

---

## Core Competencies

| 🧩 **E-Commerce & Ops Automation** | 🧠 **AI / AX Systems** | 🛰️ **Public Infra & Monitoring** |
|:---|:---|:---|
| ERP·오픈마켓 다채널 상품 등록 자동화<br>마스터 DB → 채널 어댑터 구조<br>재고·가격·CS 루틴의 코드화<br>사람의 판단이 필요한 지점만 남기는 설계 | 근거 인용형 RAG · 도구 호출 에이전트<br>LLM 출력의 계약 고정과 평가 하네스<br>판정 로직을 무상태 함수로 분리<br>환각을 프롬프트가 아닌 데이터 구조로 차단 | 실시간 단말 상태 수집·장애 등급화<br>무중단 이관과 외부 워치독<br>현장 점검 입력의 모바일 전환<br>장애·민원의 수치화와 자동 보고 |

---

## Featured Projects

### 01 · 09 CATALYST — 커머스·ERP 통합 자동화

`Python` `FastAPI` `Playwright` `PostgreSQL` `Cloudflare Workers`

- **Problem** — 상품 정보는 ERP에, 판매는 오픈마켓 5개 채널에 흩어져 있었습니다. 채널마다 등록 화면과 입력 규칙이 달라, 상품 하나를 올리는 데도 사람이 화면을 오가며 반복 입력해야 했습니다.
- **Solution** — ERP 상품·재고를 마스터 DB로 모으고, 채널별 입력 계약을 코드로 고정한 어댑터가 등록을 대신합니다. 카테고리 추천·동일 상품 판정·금칙어 교정은 AI가 맡되, 판정 엔진은 입력을 저장하지 않는 무상태 컨테이너로 떼어내 Cloudflare Worker 뒤에 두었습니다(공개 주소 없이 서비스 바인딩으로만 연결).
- **Stack & Impact** — 판정 계약을 문서로 고정하고, 계약 예시를 매일 HTTP로 다시 돌려 응답이 글자까지 같은지 대조합니다. 계약이 어긋나면 배포가 멈춥니다. 채널이 늘어도 판정 로직은 그대로이고, 새 채널은 입력 변환만 추가하면 됩니다.

### 02 · insureAX — 근거 추적형 AI 약관 분석·상담 지원

`Python` `FastAPI` `SQLite(WAL·FTS5)` `Litestream` `Claude · Gemini` `React 19`

- **Problem** — 보험 약관 상담은 답의 출처를 대야 합니다. 생성형 AI는 그럴듯한 문장을 만들 수 있지만, 상담원이 고객에게 인용할 수 있는 근거를 보장하지 못합니다.
- **Solution** — 약관 PDF를 조항 단위로 구조화하고, 원문 해시(SHA-256)와 파싱 버전을 함께 보관해 답변이 어느 원문·어느 버전에서 나왔는지 끝까지 추적합니다. 답변은 문장을 생성하는 대신 원문 오프셋 슬라이스만 인용하고, 근거가 없으면 폐기합니다(fail-closed). Claude·Gemini는 같은 인터페이스 뒤에 두어 교체할 수 있게 분리했습니다.
- **Stack & Impact** — 조항 검색(FTS5) → 도구 호출 기반 답변 → 인용·감사 로그 기록까지 파이프라인 안에 두고, 개인정보 마스킹·답변 비용 집계·품질 평가 하네스를 함께 운영합니다. 화면은 PDF.js·Tesseract 기반 React PWA로, 원문 조항과 답변을 나란히 놓고 검수합니다.

### 03 · NPMS — 학교 무선망 구성도·AP배치도 표준화 플랫폼

`Python` `Node.js` `elkjs` `SVG` `Cloudflare Workers · D1`

- **Problem** — 기관마다 제각각이던 무선망 구성도와 AP배치도는 담당자가 바뀔 때마다 다시 그려졌고, 같은 망을 두 사람이 다르게 그리는 일이 반복됐습니다.
- **Solution** — 장비·포트·회선 규칙(장비 1:1 크기, 포트 좌/우 정렬, PoE 그룹 계위, 10G 정책)을 계산 커널로 만들고, 규칙 위반은 배포 전에 오류로 반환합니다. 애매한 연결은 추정하지 않고 오류로 돌려보내는 쪽을 택했습니다. 구성도·배치도·선번장·장비목록은 같은 원장에서 생성되고, 브라우저에서 직접 열람·편집합니다.
- **Stack & Impact** — 레이아웃 커널을 순수 계산 모듈로 분리해 Python·Node 양쪽에서 회귀 시험합니다. 산출물이 한 원장에서 나오므로 문서와 도면이 서로 어긋나지 않고, 담당자가 바뀌어도 같은 그림이 나옵니다.

### 04 · 서울시 BIT 실시간 관제·유지보수 자동화

`Python` `FastAPI` `Playwright` `numpy·scipy` `SQLite` `Cloudflare Workers · KV`

- **Problem** — 서울시 전역 버스정보안내단말(BIT)의 장애는 신고가 들어와야 알 수 있었습니다. 현장 조치 기록과 일일 보고는 수기였고, 서버가 멈추면 아무도 그 사실을 모른 채 시간이 흘렀습니다.
- **Solution** — 단말 상태를 주기적으로 수집·대조해 장애를 자동 판정·등급화하고, 조치 등록에서 일일 현황 보고 발송까지 한 흐름으로 묶었습니다. 사람이 하던 게시·수집은 Playwright가 대신하고, 로그인·세션·VPN 경로는 어댑터로 분리해 한 경로가 막혀도 다른 경로로 넘어갑니다. 현장 점검 입력은 모바일 웹으로 옮겼습니다.
- **Stack & Impact** — 서버를 클라우드로 무중단 이관하면서 이관 일정과 검증 절차를 직접 설계했고, 이관 후에는 외부 워치독이 주기적으로 서버를 확인해 침묵 시 알림을 보냅니다. 서버가 꺼져도 "아무 말도 없는 상태"가 되지 않습니다. 도로망 기반 이동 경로 계산과 민원 분석을 붙여 장애가 어디서 얼마나 오래 걸리는지 수치로 봅니다.

### 05 · ONE80 — 시간제 공간 예약 플랫폼 (파일럿)

`TypeScript` `Next.js 16` `React 19` `Drizzle` `Auth.js` `Cloudflare Workers · D1` `Toss Payments`

- **Problem** — 다트룸 같은 공간을 시간 단위로 파는 매장은 예약·결제·취소·노쇼 정책을 각자 손으로 관리하고 있었습니다. 매장마다 규칙이 달라 범용 예약 도구를 그대로 쓰기 어려웠습니다.
- **Solution** — 시간 슬롯 홀드와 확정, 등급별 취소 시한·제한 횟수를 담은 노쇼 정책 엔진, 자동 환불, 예약 알림, 동의 버전 관리, 접근 로그를 도메인으로 설계했습니다. 매장(호스트)과 예약자(게스트) 화면을 분리하고, 매장별 데이터 경계와 역할 기반 권한(RBAC)을 스키마·쿼리 레벨에서 강제합니다.
- **Stack & Impact** — Next.js(App Router) + Drizzle + Auth.js를 Cloudflare Workers(OpenNext)에서 돌리고 D1을 씁니다. 결제는 Toss 결제위젯, 알림은 알림톡·문자 이중화로 어댑터를 분리해, 한쪽이 막혀도 예약 흐름이 끊기지 않게 했습니다.

---

## Architecture Pattern

대표 프로젝트는 도메인이 달라도 같은 뼈대를 씁니다. **판정·계산 로직을 외부 의존에서 떼어내 무상태로 만들고, 경계마다 계약을 고정하는 것**이 공통점입니다.

```mermaid
flowchart TD
    C["브라우저 · 현장 모바일"] --> W["Cloudflare Worker<br/>인증 게이트 · 호출 기록 · 정적 자산"]
    W -->|"service binding (공개 주소 없음)"| F["FastAPI 컨테이너<br/>판정 · 계산 · 수집 오케스트레이션"]
    F --> DB[("SQLite WAL + FTS5")]
    DB -.->|Litestream| BK[("객체 저장소<br/>연속 백업 · 시점 복구")]
    F --> X["Playwright · 외부 API<br/>사람이 하던 읽기 · 등록 · 수집"]
```

AI 프로젝트에서는 근거를 답변과 분리하지 않고 같은 파이프라인에 묶습니다.

```mermaid
flowchart LR
    P["약관 · 원문 PDF"] --> S["조항 단위 구조화<br/>원문 해시 · 파싱 버전"]
    S --> I[("조항 인덱스 FTS5")]
    Q["상담원 질문"] --> A["도구 호출 에이전트<br/>Claude · Gemini"]
    I --> A
    A --> R["근거 인용<br/>근거 없으면 폐기"]
    R --> L[("감사 로그 · 비용 집계")]
```

저장 계층은 프로젝트에 맞춰 SQLite(연속 백업) · PostgreSQL · D1 중에서 고릅니다.

---

## Working Principles

1. **입력 계약을 하나로 고정한다** — 채널과 화면이 늘어도 판정 로직은 그대로. 새 채널은 입력 변환만 추가합니다.
2. **계약 문서를 테스트로 만든다** — 실제 예시를 다시 돌려 응답이 글자까지 같은지 대조하고, 어긋나면 배포를 멈춥니다.
3. **추정하지 않고 오류로 돌려준다** — 애매한 데이터는 자동 추정 대신 명시적 오류. 조용한 오답보다 시끄러운 실패가 쌉니다.
4. **비밀값은 코드에 없다** — 저장소에는 `.env.example`만, 실제 값은 시크릿 저장소와 배포 환경변수에만 둡니다.
5. **무중단으로 옮긴다** — 새 경로를 먼저 띄워 검증한 뒤 옛 경로를 닫고, 되돌릴 지점을 남깁니다.

---

## Career & Education

인프라 13년 + 서비스 개발·운영 3년. 네트워크·서버를 현장에서 다루던 시절의 감각 위에, 지금은 백엔드·프론트·클라우드 배포를 직접 얹었습니다.

| 기간 | 소속 / 과정 | 역할 |
|:---|:---|:---|
| 2026.02 – 재직 중 | (주)이츠 | 서울시 BIT 실시간 관제·유지보수 자동화 — 백엔드·자동화 아키텍트 |
| 2025.09 – 재직 중 | 주식회사 세종아이티엘 | 교육청 무선망(NPMS) 표준화·산출물 자동화 — 풀스택·PM |
| 2024.01 – 재직 중 | 애플파이솔루션즈 | AI·커머스 서비스 기획·개발·운영 — 총괄 아키텍트 |
| 2000 – 2014 | IT 인프라 기술지원·기술영업 | Cisco 네트워크·서버 제안·설계·구축·장애 대응 |
| 2025.03 – 재학(휴학) | 한양대학교 ERICA 경제학부 | 편입 — 기술과 사업 언어를 함께 다루기 위한 학습 |
| 1995 – 2000 | 명지전문대학 기계설계과 | 전문학사 |

**Certifications** — CCNP (2000) · MCSA (2001) · 네트워크관리사 2급 (2004)

**Training** — ITS 빅데이터 활용 풀스택 전문가 양성 (950시간, 2024) · AI 기반 클라우드 애자일 자바 풀스택 개발자 양성 (2025)

---

## Repository Policy

대표 프로젝트 5종은 고객사·회사 자산과 개인정보를 포함하므로 **모두 비공개**로 운영합니다. 공개 저장소에는 이 프로필 문서만 둡니다.

면접·미팅에서는 코드 워크스루, 아키텍처 설명, 문서·화면 산출물을 함께 보여 드릴 수 있습니다.

<div align="center">
<sub>Last updated 2026-12</sub>
</div>
