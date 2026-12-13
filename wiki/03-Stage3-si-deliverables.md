# Stage 3 — `/si-deliverables` (v2.3)

국내 공공 SI 수행 정석(`RTM → WBS 42개 공정(가중치 100%) → [초기 고객사 테일러링 협의서 문서 합의 → JSON 자동 변환] → 활성 PBS → 3단계 감리`)에 따라 착수·분석·설계·시험 기준선을 구축합니다.

## 고객사 테일러링 문서 기반 SSOT 원칙
- 고객사·PMO·PM은 raw JSON을 직접 수정하지 않고, 자동 생성되는 **협의 문서 3종**(`deliverables/export/산출물_테일러링_협의서.xlsx` · `.docx` · `00-1-산출물-테일러링-협의서.md`)으로 `확정 / 통합 / 제외 / 추가`를 합의합니다.
- 합의 완료된 문서(`.xlsx` / `.docx` / `.md`)를 `confirm-tailoring --tailoring <문서경로>`에 입력하면 스킬이 자동으로 파싱해 내부 SSOT(`work/tailoring_agreement.json`)로 변환·잠금(`CONFIRMED`)합니다.
- 확정된 테일러링 기준선은 후속 **`si-nexi-bridge` · `si-operations` · `si-handover-sm` 전체에 자동 연동**되어 `제외`/`통합` 산출물을 감리·개발·이관에서 자동 분리합니다.

## 이중 입력 경로 (`stack` vs `standalone`)
- **Path A · 적층 (`stack`, 자동 기본)**: `rfp-analysis`의 `docs/`가 있으면 원문 재분석 없이 그 위에 바로 쌓아 올립니다.
- **Path B · 단독 (`standalone`)**: `docs/` 없이 신규 투입된 프로젝트에서 원본 RFP만으로 직접 추출합니다.

## 주요 명령어
```bash
# 기존 rfp-analysis 위에 적층하여 전체 기준선 + 고객 협의서 3종 생성 (DRAFT 상태)
/si-deliverables full

# 선행 분석 없이 원본 RFP만으로 단독 생성
/si-deliverables full --rfp 신규RFP.md --mode standalone

# 고객사 협의 완료 문서(.xlsx / .docx / .md)를 입력해 내부 JSON 자동 변환 + CONFIRMED 잠금
/si-deliverables confirm-tailoring --tailoring deliverables/export/산출물_테일러링_협의서.xlsx

# 부분 실행 모드
/si-deliverables wbs        # 42공정 WBS + 간트 Excel
/si-deliverables tailor     # 고객 협의서 3종(XLSX·DOCX·MD) + 테일러링 초안(DRAFT)
/si-deliverables analysis   # 공식 5시트 요구사항정의서·RTM Excel
```

## 핵심 실무 산출물 (`deliverables/`)
- `deliverables/export/산출물_테일러링_협의서.xlsx` · `.docx` · `00-1-산출물-테일러링-협의서.md` — **고객사·PMO 합의 원본 문서 3종** (드롭다운·고객추가 시트 포함)
- `deliverables/export/요구사항정의서_및_추적표_RTM.xlsx` — **공식 5시트** (표지/이력, 집계 요약 `COUNTIFS`, 요구사항정의서 414행, 2단 병합헤더 추적표 414행, 변경이력 + 드롭다운)
- `deliverables/export/WBS_공정계획표.xlsx` — 2시트 (42개 활동 가중치 100% + 월별 간트)
- `deliverables/export/SI_산출물_마스터패키지.xlsx` — 7시트 마스터 패키지
- `deliverables/export/사업수행계획서_초안.docx` · `deliverables/deliverables-dashboard.html` (오프라인 간트 대시보드)

## 기계 검증 (`si_verify.py` · 12게이트)
```bash
python3 ~/.cucu/skills/si-deliverables/scripts/si_verify.py . --out deliverables
```
