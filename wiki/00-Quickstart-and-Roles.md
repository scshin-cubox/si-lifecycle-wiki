# 설치 확인 및 역할별 30초 빠른 시작

## 1. 명령어를 외우지 않아도 되는 2가지 기본 패턴
1. **대화형 마법사 (권장)**: `cucu` TUI에서 **인자 없이 스킬 이름만 입력**하면 작업폴더 파일을 자동 탐지해 `AskUser` 질문으로 안내합니다.
   ```bash
   /rfp-analysis
   /si-proposal
   /si-deliverables
   /si-nexi-bridge
   /si-operations
   /si-handover-sm
   ```
2. **도움말·케이스 스터디 조회 (파일 변경 0건)**: 어떤 스킬이든 뒤에 `help`를 붙입니다.
   ```bash
   /rfp-analysis help case
   /si-deliverables help catalog
   /si-proposal help
   ```

## 2. 필수 Python 환경 확인
```bash
python3 -c "import openpyxl, docx, pptx, pypdf, fitz; print('ALL OK')"
```

## 3. 역할(Persona)별 30초 진입표

| 역할 | 목표 작업 | 바로 입력할 명령어 | 열어볼 핵심 파일 |
|---|---|---|---|
| **영업 · 경영진** | 공고 당일 Bid/No-Bid 신속 보고 | `/rfp-analysis 제안요청서.pdf gate` | `docs/executive-report.html` |
| **제안 PM · 작성자** | PowerPoint 장표별 복붙 원고·414건 조견표 | `/si-proposal pack` | `proposal/proposal-warroom.html` |
| **제안 Red Team** | 완성 제안서 PPTX/PDF 감점·과장 검수 | `/si-proposal review --input 제안서.pptx` | `proposal/export/RedTeam_검수지적대장.xlsx` |
| **발표 PM (D-1)** | 완성 발표 PPTX 1:1 20분 대본·Q&A | `/si-proposal pt-prep --input 발표.pptx --minutes 20` | `proposal/export/PM발표_대본_큐시트_및_QA방어집.docx` |
| **착수 PM · PMO** | WBS·56종 테일러링 → 고객 합의 잠금 | `/si-deliverables full` → `confirm-tailoring` | `deliverables/export/요구사항정의서_및_추적표_RTM.xlsx` |
| **개발 PL · NEXI** | RTM 슬라이스 NEXI 시드 주입 및 결과 역반영 | `/si-nexi-bridge bootstrap` → `sync-back` | `nexi-seed/REQUEST.md`, `04-NEXI-감리증빙-매핑표.md` |
| **수행 PM · QA** | 주간 EVM·CR·3단계 감리·개통판정·AI 실측 | `/si-operations all --code <소스경로>` | `operations/operations-dashboard.html` |
| **운영 SM · 준공** | 56종 이관·매뉴얼·월간 SLA 방어·차기 환류 | `/si-handover-sm all --month 2029-12` | `handover/handover-sm-dashboard.html` |
