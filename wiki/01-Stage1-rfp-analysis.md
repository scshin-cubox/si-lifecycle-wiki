# Stage 1 — `/rfp-analysis` (v3.2)

APMP·Shipley 및 공공 SI 정석에 따라 RFP를 **1-Control + 6-Layer(L1~L6)**로 해체하고, 실제 자사 소스코드를 직접 감사(**Code-First**)해 브로슈어와 코드 간 괴리(`Doc-Code Drift`)를 사전에 차단하는 입찰 분석 컨트롤러입니다.

## 주요 명령어
```bash
# 신규 RFP 전체 분석 + 자사 문서·소스 Code-First 비교
/rfp-analysis "제안요청서.hwpx" full --profile public-si --company ~/Downloads/ <자사_소스_경로>

# 공고 당일 신속 Bid/No-Bid 의사결정 보고
/rfp-analysis "제안요청서.pdf" gate --profile public-si

# 발주처 질의회신서 · 정정공고 Diff 반영
/rfp-analysis "제안요청서.md" amend --reply 발주처_질의회신서.pdf

# 경영진 HTML + Excel/Word만 재생성
/rfp-analysis "제안요청서.md" exec

# 중단 지점부터 체크포인트 재개
/rfp-analysis "제안요청서.md" full --resume
```

## 6개 레이어 구성
| 레이어 | 역할 | 주요 산출물 (`docs/`) |
|---|---|---|
| **L1 Auditor** | `.hwpx`/`.pdf` 변환, 전수 스캔, 도표 이미지 판독 | `00-coverage.md`, `00-id-index.md`, `00-visual-assets.md` |
| **L2 Bid/Risk** | Ⅴ·Ⅵ·Ⅶ 역순 해체, 100점 배점 역설계, 원가·독소조항·지분 시뮬레이션 | `L2-01-bid-decision-and-scoring.md`, `L2-02-commercial-risk-and-cost.md` |
| **L3 Architect** | Ⅳ장 해체, Compliance Matrix(RTM), 8대 전문 기술분석 | `L3-01-compliance-matrix.md`, `01~09` 전문문서 |
| **L4 Code-First** | 실제 소스 정적 스캔, `Doc-Code Drift` 대장, Fit-Gap + **6→1 환류 자산(`company_lessons_learned.json`) 자동 재사용** | `L4-01~03` Fit-Gap·Drift·보완 백로그 |
| **L5 Strategist** | 5대 Win Theme, Ghosting, Storyboard, PT 20장 구성안, 3-Tier 질의서 | `L5-01-win-strategy-and-storyboard.md`, `10-inquiry.md`, `11-official-letter.md` |
| **L6 Exec/Export** | 쉬운 한국어 단일 오프라인 경영진 HTML(`--strict`), 7시트 Excel, 공문 Word | `docs/executive-report.html`, `RTM_FitGap_Storyboard.xlsx`, `발주기관_질의공문.docx` |

## 기계 검증 (`rfp_verify.py` · 8게이트)
```bash
python3 ~/.cucu/skills/rfp-analysis/scripts/rfp_verify.py .
```
