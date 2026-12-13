# Stage 5 — `/si-operations` (v1.0)

착수 이후 개통까지 매주·매월 반복되는 **진척/EVM 통제, 과업변경(CR), 3단계 감리 자가진단·CAPA, 7대 개통 출구판정, 실제 Git 코드 역공학 및 `QUR-02`/`PMR-04` AI 생성코드 품질실측**을 수행합니다.

## 7개 운영 모드
| 모드 | 기능 | 주요 산출물 (`operations/`) |
|---|---|---|
| `weekly` | 42개 WBS 기반 PV/EV/SPI 진척 계산 + Word 주간보고서 | `01-주간진척-EVM-보고서.md`, `주간진척보고서.docx` |
| `cr` | 과업변경(CR) 공수·일정·RTM 영향분석 + 별첨10 요청서 | `02-과업변경-CR-영향분석.md` |
| `audit-prep` / `capa` | 요구정의·설계·종료 3단계 감리 사전 자가진단 & 시정조치(CAPA) | `03-감리자가진단-및-개통판정.md`, `감리자가진단_CAPA_개통판정_대장.xlsx`(5시트) |
| `golive` | 7대 개통 출구기준 Go / Conditional / No-Go 판정 | `03-감리자가진단-및-개통판정.md` |
| `sync-code` / `ai-metrics` | 실제 Git 저장소 역공학(소스·테스트·API·SQL) + AI 태그 커밋 분기 실측 | `코드역공학_및_AI품질실측.xlsx`(3시트) |
| `external` | 외부연계(14,670종)·직접구매 SW(30종)·3회 모의이관 추적 | `감리자가진단_CAPA_개통판정_대장.xlsx` 5번 시트 |
| `all` | 위 전체 + 5탭 오프라인 운영 지휘센터 HTML 일괄 생성 | `operations/operations-dashboard.html` |

## 주요 명령어
```bash
# 전체 수행 운영 패키지 일괄 생성 (실제 소스 저장소 역공학 포함)
/si-operations all --code <자사_소스_경로>

# 주간 진척 보고서만 빠르게 갱신
/si-operations weekly
```

## 기계 검증 (`ops_verify.py` · 6게이트)
```bash
python3 ~/.cucu/skills/si-operations/scripts/ops_verify.py . --out operations
```
