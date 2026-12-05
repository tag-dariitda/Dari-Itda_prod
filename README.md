<p align="center">
  <img src="./assets/banner.jpg" alt="Dari-Itda — AI Civic Policy Proposal Assistant" width="100%" />
</p>

<h1 align="center">다리잇다 (Dari-Itda)</h1>

<p align="center">
  <strong>시민의 흩어진 말을, 정책으로 잇는 다리.</strong><br />
  <em>An AI civic-tech assistant that bridges citizens' raw ideas to evidence-based public policy proposals.</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Backend-FastAPI%20(Python)-22303F?style=flat-square" alt="FastAPI" />
  <img src="https://img.shields.io/badge/Frontend-Vanilla%20HTML%2FCSS%2FJS-22303F?style=flat-square" alt="Vanilla Frontend" />
  <img src="https://img.shields.io/badge/LLM-Gemini%20%2B%20Claude%20Fallback-5A6B7C?style=flat-square" alt="LLM Fallback" />
  <img src="https://img.shields.io/badge/Data-10%2B%20Korean%20Gov%20APIs-22303F?style=flat-square" alt="Korean Gov Open APIs" />
  <img src="https://img.shields.io/badge/Accessibility-WCAG%20AA%20(8%20Modes)-CDEA3F?style=flat-square&labelColor=22303F" alt="WCAG AA 8 Modes" />
</p>

---

## Overview / 프로젝트 소개

**다리잇다(Dari-Itda)**는 시민이 일상에서 겪는 문제를 **법령·통계·예산·선례 근거가 붙은 정책제안서**로 바꿀 수 있도록 돕는 AI 어시스턴트입니다.

대한민국 공공데이터 어댑터 10종 이상과 멀티 프로바이더 LLM(Gemini + Claude 폴백)을 결합해, 국민신문고·주민참여예산·정책공모·지방의회에 제안서를 **제출하기 전에** 약점을 진단하고 출처가 명시된 근거로 보강합니다.

> **Product Principle — 채택을 약속하지 않습니다.**
> 증명하는 것은 *'들렸음'*이지 *'채택됨'*이 아닙니다. 모든 근거에는 출처를 함께 남기며, 부풀린 수치나 연출된 성과 대신 검증 가능한 공공데이터만 연결합니다.

*In English:* **Dari-Itda** helps everyday citizens turn plain-language civic issues into structured, evidence-backed policy proposals ready for municipal councils, participatory budgeting, and national petition portals. By running **10+ official Korean government Open API adapters** alongside **8 AI civic workflows** (with Claude and Gemini multi-provider fallback), Dari-Itda identifies missing statutory citations, fiscal context, and reviewer blind spots *before* submission.

---

## Why Dari-Itda? / 무엇을 해결하나

시민이 정책 제안을 포기하거나 반려되는 가장 흔한 이유는 아이디어가 부족해서가 아니라 **행정 언어와 근거의 장벽** 때문입니다.

- **반려 사유 3대 축**: 근거 부족 · 소관 불명확 · 실현가능성 미검증
- **언어 장벽**: 시민의 32.3%가 공공기관 언어를 "어렵다"고 응답 *(쉬운 공공언어 인식 조사)*, 디지털 격차의 본질은 접근(96.5%)이 아니라 역량(65.6%)과 언어 *(NIA 2024)*
- **신뢰 회복의 열쇠**: 시민이 자신의 의견이 *'들렸다'*고 느낄 때 정부 신뢰도는 약 3배 상승하며, 지역 목소리 반영이 지방정부 신뢰를 가장 크게 높입니다 *(OECD Government at a Glance 2025)*

다리잇다는 시민의 한 줄 초안 위에 공식 법령·통계·예산·선례를 자동으로 대조해 **공직자와 심사위원이 검토할 수 있는 문서**로 다듬습니다.

*In English:* Most citizen proposals are rejected not for lack of merit, but because of administrative jargon and missing evidence—specifically insufficient citations, unclear agency jurisdiction, or unverified feasibility. According to public surveys and OECD (2025) / NIA (2024) findings, bureaucratic language remains a primary barrier, yet trust in government roughly triples when citizens feel genuinely heard. Dari-Itda bridges this gap by automatically attaching verified statutes, budgets, statistics, and precedents to a citizen's initial draft.

---

## Core Features / 핵심 기능 (8 AI Civic Workflows)

<p align="center">
  <img src="./assets/workflows.jpg" alt="Dari-Itda 8 AI Civic Workflows" width="100%" />
</p>

시민의 작업 흐름에 맞춰 **근거 찾기 → 약점 점검 → 문장 다듬기** 3묶음, 총 **8개 AI 워크플로**를 3단 블록 에디터(원본 · 에디터 · AI 패널)에서 제공합니다.

| 단계 | 워크플로 | 설명 | 연동 공공데이터 / 엔진 |
| :--- | :--- | :--- | :--- |
| **근거 찾기** | ⚖️ **조문 대조** | 초안 속 관련 법령·자치법규(조례) 자동 검색 및 소관 부처·조문 분석 | 법제처 국가법령정보 · 자치법규 · 열린국회정보 |
| **근거 찾기** | 🔍 **유사제안·통계** | 과거 공개 제안 선례 비교 및 최근 5년 국민 제안 접수·채택률 추이 제공 | 국민권익위(공공데이터포털) · 행안부 통계연보 |
| **근거 찾기** | 🧭 **영향·사각지대** | 지역 인구·예산·교육 데이터 기반 파급효과 및 정책 사각지대 분석 | KOSIS · 열린재정 · 지방재정365 · 학교알리미 · 온통청년 |
| **근거 찾기** | 📚 **문헌 인용** | 정책 논거를 뒷받침할 학술 자료 및 공신력 있는 참고문헌 보강 | 국립중앙도서관 Open API |
| **약점 점검** | 🛡️ **레드팀 심사** | 심사위원·담당 공무원 페르소나 관점에서 예상 반려 사유와 반론을 사전 비평 | Multi-Provider LLM (Gemini / Claude) |
| **약점 점검** | ✅ **채택 기준 체크** | 지방자치단체·공모 심사 기준 기반 체크리스트 자동 점검 | 규칙 기반 검증 + LLM |
| **약점 점검** | 👤 **수혜자 페르소나** | 지역·인구 통계를 반영한 구체적 수혜자 시나리오 생성 | 공공 통계 + LLM |
| **문장 다듬기** | ✏️ **행정 문체 교정** | 어려운 행정 용어 순화·구조화 및 섹션별 **받아들이기 / 버리기** 인라인 Diff 반영 | Multi-Provider LLM |

### 문서 입출력 및 에디터 UX
- **다양한 문서 추출 입력**: `DOCX`, `HWPX`, `HWP`, `PDF` 문서에서 텍스트를 추출해 바로 초안으로 편집
- **인라인 제안 반영**: AI 분석 결과를 현재 편집 중인 섹션에 제안 형태로 띄워 원클릭으로 **받아들이기 / 버리기** 가능 (직접 수정 시 내 글로 전환)
- **제출용 문서 내보내기**: 출처와 근거가 정리된 최종 제안서를 `DOCX` 파일로 즉시 내보내기

*In English:* Inside a 3-pane block editor (Source · Editor · AI Panel), Dari-Itda organizes **8 AI workflows** into three stages: **Find Evidence** (statutes & local ordinances, similar past proposals & 5-year adoption stats, regional fiscal/statistical impact, and academic literature), **Stress-Test** (a Red Team reviewer persona highlighting likely rejection reasons, an adoption checklist, and data-grounded beneficiary personas), and **Refine** (plain administrative tone editing with inline Accept/Reject diffs). Users can upload `DOCX`, `HWPX`, `HWP`, or `PDF` drafts and export a submission-ready `DOCX` with full source citations.

---

## System Architecture / 시스템 아키텍처

<p align="center">
  <img src="./assets/architecture.jpg" alt="Dari-Itda System Architecture" width="100%" />
</p>

```mermaid
flowchart LR
    subgraph Client["Frontend (Vercel Static)"]
        UI["3-Pane Block Editor<br/>Vanilla HTML/CSS/JS · Zero-Build<br/>WCAG AA (8 Modes)"]
    end

    subgraph Gateway["API Gateway (Render · FastAPI)"]
        API["FastAPI Server (server/app.py)<br/>Sliding-Window Rate Limit · CORS<br/>Doc Extract (DOCX/HWPX/HWP/PDF) · DOCX Export"]
        DB[("Supabase<br/>Auth & DB")]
        CACHE[("Response Cache")]
    end

    subgraph AI["AI Provider Layer"]
        ROUTER["LLM Router & Fallback"]
        GEMINI["Gemini 2.5 Flash (Primary)"]
        FALLBACK["Gemini Flash-Lite / Claude Sonnet (Fallback)"]
    end

    subgraph Data["Korean Public Data Layer"]
        RELAY["Seoul Relay (Vercel icn1)<br/>Strict Host/Path Allowlist · HTTPS GET<br/>Timing-Safe Key Auth"]
        GOV["10+ Korean Gov Open APIs<br/>Law · Ordinance · ACRC/MOIS · KOSIS<br/>OpenFiscal · Lofin365 · Assembly<br/>SchoolInfo · National Library · Youth"]
    end

    UI --> API
    API --> DB
    API --> CACHE
    API --> ROUTER
    ROUTER --> GEMINI
    GEMINI -. "Transient / Quota Fallback" .-> FALLBACK
    API --> RELAY
    RELAY --> GOV
```

### 주요 설계 결정 (Key Architectural Decisions)

1. **프런트/백엔드 분리 배포 & 무빌드(Zero-Build) 프런트엔드**
   - 프런트엔드는 빌드 도구 없는 바닐라 HTML/CSS/JS로 구성해 Vercel 정적 호스팅으로 초고속 서빙하며, 긴 LLM·공공데이터 조합 요청은 Render의 FastAPI 백엔드(`server/app.py`)에서 비동기(`httpx.AsyncClient`)로 처리합니다.
   - 비로그인 방문자 화면은 런타임 외부 API 호출을 발생시키지 않아 콜드스타트·비용·장애 리스크를 차단합니다.

2. **멀티 프로바이더 LLM 라우터 & 자동 폴백**
   - 주력 모델(Gemini 2.5 Flash)의 일시적 장애·할당량 초과 시 예비 모델(Gemini Flash-Lite) 및 **Claude Sonnet**으로 자동 전환합니다.
   - 영구 오류(해석 실패 등)와 일시적·계정 오류를 구분해 불필요한 재시도를 방지하고, 공급자 오류 원문을 클라이언트에 직접 노출하지 않습니다.

3. **서울 중계 레이어 (`Seoul Relay`, Vercel `icn1`)**
   - 해외 리전(Render US)에서 접속이 차단되는 한국 정부 Open API(법제처, 공공데이터포털, KOSIS, 열린국회정보, 열린재정, 지방재정365 등)를 한국 리전(`icn1`)에서 안전하게 경유합니다.
   - **열린 프록시 차단 설계**: 허용 호스트·API 경로 프리픽스 화이트리스트, `HTTPS` + `GET` 전용, 경로 인코딩(`%`)·역슬래시·`..` 차단, 리다이렉트 홉마다 동일 정책 재검증, `timingSafeEqual` 기반 키 인증, `Cache-Control: private, no-store` 적용.

4. **보안 및 비용 보호**
   - IP 기반 슬라이딩 윈도우 레이트리밋(일반 API와 LLM·임베딩 등 고비용 엔드포인트 별도 상한 적용).
   - 모든 정부 API 키 및 LLM 키는 서버 런타임 환경변수로만 주입되며, 클라이언트 코드·응답·LLM 프롬프트에 절대 노출하지 않습니다.

*In English:* Dari-Itda separates a zero-build vanilla HTML/CSS/JS frontend (hosted statically on Vercel with no external runtime API calls for anonymous visitors) from an async Python FastAPI gateway on Render. Its LLM router defaults to Gemini 2.5 Flash and automatically falls back to Flash-Lite or Claude Sonnet on transient or quota errors without exposing raw provider errors. Because several Korean government Open APIs block overseas IPs, a dedicated **Seoul Relay** on Vercel (`icn1`) proxies only strictly allowlisted HTTPS `GET` paths with timing-safe key authentication, redirect re-validation, and `no-store` caching, complemented by per-IP sliding-window rate limits.

---

## Connected Korean Public Data Adapters / 연동 공공데이터 (10+종)

| 구분 | 제공 기관 / 서비스 | 활용 용도 |
| :--- | :--- | :--- |
| 법령 | 법제처 국가법령정보 (`law.go.kr`) | 현행 법률·시행령·시행규칙 조문 및 소관부처 조회 |
| 자치법규 | 법제처 자치법규 (조례) | 지방자치단체 조례 근거 및 개정 선례 확인 |
| 유사제안 | 국민권익위원회 (공공데이터포털) | 과거 공개 제안 검색 및 유사 사례 비교 |
| 제안 통계 | 행정안전부 통계연보 (국민 제안) | 최근 5년 국민 제안 접수·채택·채택률 추이 제공 |
| 국가통계 | 통계청 KOSIS Open API | 지역·인구·사회 지표 기반 영향 및 사각지대 분석 |
| 국가재정 | 기획재정부 열린재정 | 중앙정부 예산·총지출·재정사업 근거 조회 |
| 지방재정 | 행정안전부 지방재정365 (146개 카탈로그) | 지자체별 예산 규모·세출 구조 확인 |
| 교육 | 교육부 학교알리미 | 전국 223+ 시군구 단위 학교·교육 환경 데이터 조회 |
| 입법 | 국회사무처 열린국회정보 | 관련 발의 의안 및 입법 동향 정렬 보조 |
| 문헌 | 국립중앙도서관 Open API | 정책 논거 보강용 학술·정책 문헌 검색 |
| 청년정책 | 국무조정실 온통청년 | 중앙·지자체 청년 지원 정책 연계 조회 |

*In English:* Over **10 official Korean public data adapters** run concurrently against the user's draft—spanning national laws and local ordinances (MOLEG), past citizen proposals and 5-year acceptance statistics (ACRC & MOIS), national statistics (KOSIS), central and local government budgets (Open Fiscal & Lofin365 across 146 datasets), school data across 223+ districts (SchoolInfo), legislative bills (National Assembly), academic literature (National Library of Korea), and youth policies. Every generated claim is linked back to its official source.

---

## Accessibility & Quality Gates / 접근성 및 검증 게이트

다리잇다에서 접근성은 부가 기능이 아니라 **배포 게이트로 강제되는 정체성**입니다. 고령자, 결혼이민자(행정 한국어 장벽), 고립·은둔 청년, 시각장애인 등 다양한 시민이 동등하게 사용할 수 있도록 설계했습니다.

- **WCAG AA 대비 자동 검증**: 라이트 · 다크 · 색맹 3종 · 글씨 확대 등 **8개 모드, 152개 색상 쌍**의 대비를 CI에서 자동 검사
- **모션 접근성 강제**: `prefers-reduced-motion` 환경에서 모든 애니메이션 제거 및 무한 반복 모션 금지 검증
- **자동 검증 파이프라인 (`verify.sh`)**: `ruff` 린트 + `pytest` API 계약 테스트 + `esc` XSS 회귀 테스트 + 대비/모션 게이트

*In English:* Accessibility is enforced as a deployment gate rather than an afterthought—designed for older adults, immigrant residents navigating administrative Korean, socially isolated youth, and visually impaired citizens. Our automated CI gate (`verify.sh`) verifies **152 color-contrast pairs across 8 WCAG AA modes** (light, dark, 3 color-blindness modes, and enlarged text), enforces `prefers-reduced-motion` with zero infinite animations, and runs `ruff` linting, `pytest` API contract checks, and XSS regression tests.

---

## Tech Stack / 기술 스택

- **Frontend**: Vanilla HTML5 / CSS3 / ES Modules (Zero-build), Vercel Static Hosting
- **Backend**: Python 3, FastAPI, `httpx`, Render Web Service
- **Relay**: Node.js Serverless Function on Vercel (`icn1` Seoul Region)
- **AI / LLM**: Google Gemini (`gemini-2.5-flash` / `flash-lite`), Anthropic Claude (`claude-sonnet-4-6`)
- **Database & Auth**: Supabase (PostgreSQL + Auth)
- **Quality & CI**: GitHub Actions, `ruff`, `pytest`, custom WCAG AA contrast & motion checkers

---

## About This Repository / 저장소 안내

이 저장소(`tag-dariitda/Dari-Itda_prod`)는 **다리잇다(Dari-Itda)** 프로젝트의 공개형(Production) 저장소입니다.  
운영 환경의 시크릿과 API 키는 저장소에 포함되지 않으며, 호스팅 환경변수 및 로컬 격리 설정(`.envrc`)을 통해 런타임에만 주입됩니다.

*In English:* This repository (`tag-dariitda/Dari-Itda_prod`) is the public production repository for the **Dari-Itda** platform. No production secrets or API keys are committed; all credentials are injected strictly at runtime via hosting environment variables and isolated local configuration.
