> 🌐 **인터랙티브 웹 위키 (GitHub Pages)**: https://scshin-cubox.github.io/si-lifecycle-wiki/

# 공공 SI 전 생애주기 `cucu` 스킬 위키

> **버전**: v1.0 (2026-12-13) · **환경**: `cucu 1.0.1` (`igx-m4`, `medium`) · **범위**: 6대 공공 SI 표준 스킬(`~/.cucu/skills/`) + 자사 NEXI 킷(`nexi-kit/kit`)

이 위키는 **RFP 입찰 분석 → 제안·PT 작성/검수 → 착수·기준선 → 자사 NEXI 개발 → 수행·감리·개통 → 준공·운영(SM)·지식 환류**까지 공공 SI 사업 전 과정을 `cucu` 스킬로 실행하기 위한 공식 실무 핸드북입니다.

## 전체 6단계 순환 파이프라인

```text
[1. rfp-analysis] ──▶ [2. si-proposal] ──▶ [3. si-deliverables] ──▶ [4. si-nexi-bridge] ──▶ [5. si-operations] ──▶ [6. si-handover-sm]
     (docs/)             (proposal/)          (deliverables/)           (nexi-seed/)           (operations/)            (handover/)
        ▲                                                                                                                    │
        └──────────────────────────── work/company_lessons_learned.json (차기 입찰 실적·교훈 자동 환류) ───────────────────────┘
```

## 6대 스킬 한눈에 보기

| 단계 | 스킬명 | 핵심 역할 | 출력 폴더 | 기계 검증 | 상세 문서 |
|---|---|---|---|---|---|
| **1** | `/rfp-analysis` (v3.2) | Bid/No-Bid · 100점 역설계 · Code-First Fit-Gap/Drift · 경영진 HTML | `docs/` | 8게이트 | [Stage 1 상세](wiki/01-Stage1-rfp-analysis.md) |
| **2** | `/si-proposal` (v1.0) | PPTX 장표·복붙 워룸 · 414건 조견표 · Red Team 검수 · PM PT 대본/Q&A | `proposal/` | 7게이트 | [Stage 2 상세](wiki/02-Stage2-si-proposal.md) |
| **3** | `/si-deliverables` (v2.2) | WBS 42공정 · 2단계 고객 테일러링 · 56종 PBS · 공식 5시트 RTM Excel | `deliverables/` | 11게이트 | [Stage 3 상세](wiki/03-Stage3-si-deliverables.md) |
| **4** | `/si-nexi-bridge` (v1.0) | RTM ↔ 자사 NEXI 킷(`nexi-kit/kit`) 양방향 시드·증거지문·감리 동기화 | `nexi-seed/`, `operations/` | 5게이트 | [Stage 4 상세](wiki/04-Stage4-si-nexi-bridge.md) |
| **5** | `/si-operations` (v1.0) | 주간 EVM(SPI) · CR · 3단계 감리/CAPA · 개통판정 · 코드역공학·AI 실측 | `operations/` | 6게이트 | [Stage 5 상세](wiki/05-Stage5-si-operations.md) |
| **6** | `/si-handover-sm` (v1.0) | 준공·56종 이관 · 운영/사용자/DR 매뉴얼 · 월간 SLA/RCA/하자 · 지식 환류 | `handover/` | 7게이트 | [Stage 6 상세](wiki/06-Stage6-si-handover-sm.md) |

## 빠른 이동
- 처음 시작한다면 → [역할별 30초 빠른 시작](wiki/00-Quickstart-and-Roles.md)
- 실제 사업에 순서대로 투입하려면 → [Day 0 ~ 준공 Playbook & 데이터 버스](wiki/07-Playbook-and-DataBus.md)
- 오류가 나거나 헷갈릴 때 → [Troubleshooting & FAQ](wiki/08-Troubleshooting-and-FAQ.md)
