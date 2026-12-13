# Stage 4 — `/si-nexi-bridge` (v1.0)

공공 SI 기준선(`요구사항정의서_및_추적표_RTM.xlsx` 414행)과 자사 NEXI 개발방법론 스킬킷(`nexi-kit/kit`, 10개 스킬)을 중복 개발 없이 **입구(`bootstrap`)**와 **출구(`sync-back`)**로 양방향 연결합니다.

## 양방향 연계 매핑
| 방향 | SI 기준선 / 감리 | 자사 NEXI 킷 실물 파일 | 자동화 효과 |
|---|---|---|---|
| **Forward (`bootstrap`)** | RTM 414건 + 필수 NFR(`QUR-02`, `ECR-05`, `SER`) | `REQUEST.md` (`# 요구사항 원문`), `QUESTIONS-SEED.md`, `BACKLOG-SEED.md`, `CONTRACT-SEED-*.md` | 업무 슬라이스 단위로 NEXI 착수 입력을 즉시 생성 |
| **Reverse (`sync-back`)** | RTM `Pass/완료` + 1·2·종료 감리 증빙 (`PMR-04`/`QUR-02`) | `REQ-CONTEXT.md`, `contracts/T<N>.md`, `evidence/T<N>.md`(지문), `reviews/T<N>.md`(`APPROVE`), `screens/T<N>/*.png`, `git log feat(T#N)` | 4대 실물 증적 모두 충족 시에만 `ACCEPTED` → RTM `Pass/완료` 자동 갱신 |

## 주요 명령어
```bash
# ① 특정 업무 슬라이스 · 대표 요구사항으로 NEXI 착수 시드 생성
/si-nexi-bridge bootstrap --scope SFR-공통-민원행정 --req SFR-공통-민원행정-014

# ② (개발 저장소에서 자사 /nexi-init ~ /nexi-merge 수행 후) 실물 증적을 SI RTM·감리에 역반영
/si-nexi-bridge sync-back --nexi-repo /path/to/actual-nexi-repo

# ③ 원본 RTM Excel 직접 갱신이 필요할 때만 --write-rtm 추가
/si-nexi-bridge sync-back --nexi-repo /path/to/actual-nexi-repo --write-rtm
```

## 기계 검증 (`nexi_bridge_verify.py` · 5게이트)
```bash
python3 ~/.cucu/skills/si-nexi-bridge/scripts/nexi_bridge_verify.py .
```
