# 자주 겪는 문제 해결 (Troubleshooting & FAQ)

## 1. 증상별 해결표

| 증상 | 원인 | 해결 방법 |
|---|---|---|
| Excel/Word/PPTX 파싱 오류 | Python 패키지 미설치 | `pip3 install openpyxl python-docx python-pptx pypdf pymupdf` |
| `cucu -p`에서 마법사 선택지가 안 뜸 | 비대화형 배치 모드 특성 | 정상 폴백 동작. 대화형 마법사는 일반 `cucu` TUI에서 `/스킬명` 실행 |
| 수주 전 `/si-proposal pack` 실행 시 `si_baseline.json` 없음 | `si-deliverables` 미실행 상태 | 자동 폴백 지원(`work/defs_recon_v2.json`·`docs/00-id-index.md`에서 요구사항 추출) |
| `/si-nexi-bridge sync-back` 후 RTM이 `Pass`로 안 바뀜 | NEXI 4대 증적 중 미충족 | 계약 승인 + `evidence/T<N>.md` 지문 + `reviews/T<N>.md` `APPROVE` + `feat(T#N)` 병합 커밋 확인 |
| `ops_verify.py`에서 `ops_readme_sync` 실패 | `operations/` 내 수동 추가 MD 미등재 | `operations/README.md` 산출물 표에 해당 파일 1줄 추가 |
| `cucu` 실행 시 `malformed skill` 경고 출력 | `~/.cucu/skills/` 루트에 일반 파일 존재 | `~/.cucu/skills/` 루트의 `.md` 파일 제거 (각 스킬 하위 폴더에만 `README.md` 배치) |

## 2. 6대 스킬 일괄 무결성 자가점검 명령 (44개 게이트)
```bash
python3 ~/.cucu/skills/rfp-analysis/scripts/rfp_verify.py .
python3 ~/.cucu/skills/si-proposal/scripts/proposal_verify.py . --out proposal
python3 ~/.cucu/skills/si-deliverables/scripts/si_verify.py . --out deliverables
python3 ~/.cucu/skills/si-nexi-bridge/scripts/nexi_bridge_verify.py .
python3 ~/.cucu/skills/si-operations/scripts/ops_verify.py . --out operations
python3 ~/.cucu/skills/si-handover-sm/scripts/handover_verify.py . --out handover
```
