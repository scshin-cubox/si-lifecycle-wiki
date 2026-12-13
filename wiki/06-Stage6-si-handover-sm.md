# Stage 6 — `/si-handover-sm` (v1.0)

개통 이후 **최종 준공·56종 이관·운영사 인수인계·운영/사용자/6단계 DR 매뉴얼·월간 SLA 정산(위약금 방어)·장애 RCA·1년 하자보수**를 관리하고, 검증된 실적과 교훈을 다음 사업의 `/rfp-analysis`로 자동 환류합니다.

## 4개 핵심 모드
| 모드 | 역할 | 주요 산출물 (`handover/`) |
|---|---|---|
| **`closeout`** | 사업완료보고서 · 56종 PBS 이관 · AI 자산 IP 경계(`COR-07`) · 운영사 인수인계 9대 체크 | `01-사업완료보고서-및-인수인계서.md`, `사업완료보고서_및_인수인계확인서.docx`, `최종산출물_이관_및_인수인계_대장.xlsx`(3시트) |
| **`manuals`** | 실측 코드·연계·SIEM 기반 운영자/예방점검/6단계 DR 매뉴얼 + 사용자 매뉴얼/FAQ | `02-운영자-및-DR-비상복구-매뉴얼.md`, `03-사용자-매뉴얼-및-FAQ.md`, `운영자_예방점검_DR_매뉴얼.docx` |
| **`sla-rca`** | 월간 SLA 8대 지표(100점 Excel 동적 위약금 방어 수식) · 5-Why 장애 RCA · 1년 하자 vs 유상 CR 경계 | `04-월간SLA정산-및-장애RCA-보고서.md`, `월간SLA정산_장애RCA_하자보수_대장.xlsx`(4시트) |
| **`feedback`** | 차기 입찰 `rfp-analysis` L4 재투입용 실적·교훈 자산 + 4탭 오프라인 SM 대시보드 | `05-사업실적-교훈-및-지식환류.md`, `work/company_lessons_learned.json`, `handover-sm-dashboard.html` |

## 주요 명령어
```bash
# 준공·매뉴얼·월간 SLA/RCA·지식환류·대시보드 일괄 생성
/si-handover-sm all --month 2029-12

# 매월 운영 SLA 정산 및 장애 RCA만 갱신
/si-handover-sm sla-rca --month 2030-01
```

## 기계 검증 (`handover_verify.py` · 7게이트)
```bash
python3 ~/.cucu/skills/si-handover-sm/scripts/handover_verify.py . --out handover
```
