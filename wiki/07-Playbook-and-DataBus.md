# Day 0 ~ 준공 10단계 실전 Playbook & 데이터 버스

## 1. 신규 사업 투입 10단계 표준 절차

| 단계 | 시점 | 실행 명령어 | 팀 액션 |
|---|---|---|---|
| **1** | D+0 (공고 당일) | `/rfp-analysis RFP.hwpx gate` | 경영진에게 `docs/executive-report.html` 보고 · Go 판정 |
| **2** | D+2 (정밀 분석) | `/rfp-analysis RFP.md full --company <자료> <소스>` | Fit-Gap/Drift 확인 · `발주기관_질의공문.docx` 발송 |
| **3** | D+5 (제안 워룸) | `/si-proposal pack` | 작성 인력 전원 `proposal-warroom.html`로 PPTX 제작 착수 |
| **4** | D+10 (질의회신) | `/rfp-analysis RFP.md amend --reply 회신.pdf` | 변경사항 Diff 반영 후 `/si-proposal pack` 재갱신 |
| **5** | D+14 (제출 전) | `/si-proposal review --input 제안서.pptx --max-pages 400` | Red Team CRITICAL/MAJOR 0건 수정 후 PDF 변환 제출 |
| **6** | PT D-1 | `/si-proposal pt-prep --input 발표.pptx --minutes 20` | PM 1:1 대본·큐시트 Word 출력 및 예상 Q&A 리허설 |
| **7** | 착수 M1 | `/si-deliverables full` → 고객과 `산출물_테일러링_협의서.xlsx` 합의 → `confirm-tailoring --tailoring deliverables/export/산출물_테일러링_협의서.xlsx` | 협의 문서(.xlsx/.docx/.md) → 내부 JSON 자동 변환 및 `CONFIRMED` 잠금 (후속 3개 스킬 자동 연동) |
| **8** | 개발 M2~ | `/si-nexi-bridge bootstrap` ↔ `sync-back` | 자사 NEXI 개발 루프 실행 및 매주 RTM·감리 증빙 동기화 |
| **9** | 수행·감리 | `/si-operations all --code <저장소>` | 주간 EVM(SPI)·CR·3단계 감리 자가진단·7대 개통판정 |
| **10** | 준공·SM | `/si-handover-sm all` | 56종 이관·매뉴얼·월간 SLA 방어 + 차기 입찰 환류 JSON 보관 |

## 2. 스킬 간 공유 데이터 버스 (`work/`)

| 파일 | 생산 스킬 | 소비 스킬 | 역할 |
|---|---|---|---|
| `work/defs_recon_v2.json` · `executive_data.json` · `company_baseline.json` | `rfp-analysis` | `si-proposal`, `si-deliverables` | RFP 전수 스캔 · 배점 · Fit-Gap/Drift 기준선 |
| `work/si_baseline.json` · `tailoring_agreement.json` | `si-deliverables` | `si-proposal`, `si-nexi-bridge`, `si-operations`, `si-handover-sm` | 414건 RTM · 42개 WBS · 56종 PBS 기준선 |
| `work/nexi_sync.json` | `si-nexi-bridge` | `si-operations`, `si-handover-sm` | NEXI 실물 증적 ↔ RTM 동기화 상태 |
| `work/ops_evm.json` · `ops_audit_golive.json` · `ops_code_ai.json` | `si-operations` | `si-handover-sm` | EVM · 감리/CAPA/개통판정 · 코드/AI 품질 실측 |
| `work/company_lessons_learned.json` | `si-handover-sm` | **차기 사업 `rfp-analysis`** | 검증된 사업실적 · 재사용 자산 · 교훈 자동 환류 |

## 3. 6대 절대 안전 규칙
1. **원본·선행 산출물 비파괴**: 원본 RFP, 자사 소스, 입력 `.pptx`/`.pdf`는 절대 수정하지 않습니다.
2. **`L15082` Doc-Code Drift 금지**: 미구현 기능은 반드시 `현재 제공`과 `1차 3개월 고도화`로 분리합니다.
3. **`L15080` 모호어 금지**: `할 수 있다`·`검토 예정`·`고려 중`·`최선을 다`는 제안서에서 전수 제거합니다.
4. **허위 완료·허위 Pass 차단**: 테일러링 전 `DRAFT`, 감리 미종결 `NO-GO`, NEXI 4대 증적 미충족 시 `Pass` 반영 금지.
5. **100% 오프라인 HTML**: 모든 6개 대시보드와 본 위키 HTML은 외부 CDN/URL 0건을 보장합니다.
6. **`~/.cucu/skills/` 루트 청결**: 스킬 루트 폴더에는 스킬 디렉터리만 배치하며 루트 `README.md`를 두지 않습니다.
