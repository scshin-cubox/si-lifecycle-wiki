# Stage 2 — `/si-proposal` (v1.0)

> **현장 원칙**: 공공 SI 제안서와 PM 발표자료는 인력이 PowerPoint(PPTX)로 한 장씩 시각 설계 후 PDF로 변환 제출합니다. 본 스킬은 기계식 PPTX 자동 생성 대신 **원고·장표설계·조견표·워룸 HTML(`pack`)**, **완성 PPTX Red Team 검수(`review`)**, **PM 실제 발표 PPTX 1:1 대본·큐시트·Q&A(`pt-prep`)**에 집중합니다.

## 3개 실행 모드 & 5대 핵심 모듈

| 모드 | 포함 모듈 | 입력 | 생성 산출물 (`proposal/`) |
|---|---|---|---|
| **`pack`** | ① 장표별 설계·복붙 원고 · ② Win-Theme·과장금지 · ③ 414건 수용 조견표 | `work/executive_data.json` + `si_baseline.json` *(미존재 시 `defs_recon_v2.json` 자동 폴백)* | `01~03` MD, **`proposal-warroom.html`**(원클릭 복사), `제안서_장표설계_및_원고팩.xlsx`(4시트), `RFP_수용여부_조견표.xlsx`(3시트) |
| **`review`** | ⑤ Red Team 완성본 검수 | 사람이 만든 `--input 제안서.pptx` *(또는 `.pdf`)* | `04-RedTeam-검수리포트.md`, `RedTeam_검수지적대장.xlsx`(2시트) |
| **`pt-prep`** | ④ PM 발표 대본·큐시트·예상 Q&A | PM이 만든 `--input 발표자료.pptx` + `--minutes 20` | `05-PM발표-대본-및-큐시트.md`, `06-평가위원-예상QA-방어집.md`, `PM발표_대본_큐시트_및_QA방어집.docx` |

## 주요 명령어
```bash
# ① 제안서 작성 워룸 + 414건 조견표 생성 (rfp-analysis 직후 바로 실행 가능)
/si-proposal pack

# ② 인력이 완성한 제안서 PPTX Red Team 검수 (필수24점·Drift·모호어·수치·블라인드·과밀)
/si-proposal review --input 완성제안서.pptx --max-pages 400 --blind-terms "사명1,사명2"

# ③ PM이 완성한 발표자료 PPTX 기반 1:1 실전 20분 대본·큐시트·20문항 Q&A
/si-proposal pt-prep --input PM발표자료.pptx --minutes 20
```

## Red Team 6대 자동 적발 항목
1. **필수배점 누락** (별표 15 정성필수 24점 · 상생/하도급 10점)
2. **과장/Drift (`L15082`)** — 미구현 기능 완료 서술 적발 (`CRITICAL` → `BLOCK`)
3. **감점 모호어 (`L15080`)** — `할 수 있다`, `검토 예정`, `고려 중`, `최선을 다` (`MAJOR`)
4. **수치 불일치** — 현재 사업 `facts` 기준 FP·연계 종수 오기 적발 (`MAJOR`)
5. **블라인드 노출 (`L15088`)** — `--blind-terms` 본문 반복 표기 경고 (`MINOR`)
6. **슬라이드 과밀** — `.pptx`/`.pdf` 기준 650자 초과 장표 경고 (`MINOR`)

## 기계 검증 (`proposal_verify.py` · 7게이트)
```bash
python3 ~/.cucu/skills/si-proposal/scripts/proposal_verify.py . --out proposal
```
