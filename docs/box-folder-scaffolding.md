# Box Folder Scaffolding: OCLD Job Search Workshop

> **Purpose:** Box 폴더 구조 및 네이밍 가이드 — OCLD 팀 공유용
> **Owner:** Bella Kang
> **Shared with:** Irene Kwon, Katie, Dr. Sonali

---

## Root Folder

```
📁 [OCLD] Job Search Workshop — Copilot Prompt Playbook (Mar 2026)
```

**Naming convention:** `[팀명] 프로젝트명 — 구체 키워드 (시기)`
- Box 검색과 정렬에서 바로 찾을 수 있도록 팀명 + 날짜 포함
- 이 폴더를 Irene, Katie에게 **Editor** 권한으로 공유

---

## Folder Structure

```
📁 [OCLD] Job Search Workshop — Copilot Prompt Playbook (Mar 2026)
│
├── 📁 01_Planning
│   ├── Workshop Proposal — Mar 31 2026.pdf
│   ├── Pre-Survey Setup Guide.pdf
│   └── Research Report — Copilot × Job Search.pdf
│
├── 📁 02_Workshop Materials
│   ├── Prompt Playbook — Full Content.pdf
│   ├── Prompt Playbook — Website Link.url
│   └── Copilot Login Instructions (1-pager).pdf
│
├── 📁 03_Survey & Data
│   ├── Pre-Survey — Microsoft Forms Link.url
│   ├── Post-Survey — Microsoft Forms Link.url
│   └── (after workshop) Survey Results — Mar 31.xlsx
│
├── 📁 04_Post-Workshop
│   ├── (after workshop) Pilot Insight Report — Apr 7.pdf
│   └── (after workshop) Participant Feedback Summary.pdf
│
└── 📁 05_Assets
    ├── README — Project Overview.pdf
    ├── Website Source — GitHub Link.url
    └── Design System Reference.pdf
```

---

## Naming Rules

| Rule | Example |
|------|---------|
| 문서 이름은 **용도 — 세부** 형식 | `Workshop Proposal — Mar 31 2026.pdf` |
| 날짜는 `Mon DD YYYY` 또는 `Mon YYYY` | `Mar 31 2026`, `Apr 2026` |
| 아직 없는 파일은 `(after workshop)` prefix | `(after workshop) Survey Results — Mar 31.xlsx` |
| URL shortcut은 `.url` 확장자로 저장 | `Prompt Playbook — Website Link.url` |
| 버전 관리 필요 시 `v1`, `v2` suffix | `Workshop Proposal — Mar 31 2026 v2.pdf` |

---

## Sharing Permissions

| Person | Role | Access |
|--------|------|--------|
| Bella Kang | Owner | Editor (all folders) |
| Irene Kwon | Supervisor | Editor (all folders) |
| Katie | Supervisor | Editor (all folders) |
| Dr. Sonali | Advisor | Viewer (01_Planning, 02_Workshop Materials) |
| Workshop Participants | — | Viewer (02_Workshop Materials only, shared link) |

---

## File-to-Source Mapping

어떤 파일이 repo의 어떤 소스에서 나오는지 정리:

| Box File | Source in Repo |
|----------|---------------|
| Workshop Proposal — Mar 31 2026.pdf | `docs/proposal.md` → Export to PDF |
| Pre-Survey Setup Guide.pdf | `docs/pre-survey.md` → Export to PDF |
| Research Report — Copilot × Job Search.pdf | `docs/research.md` → Export to PDF |
| Prompt Playbook — Full Content.pdf | `docs/playbook-content.md` → Export to PDF |
| README — Project Overview.pdf | `README.md` → Export to PDF |
| Prompt Playbook — Website Link.url | `https://bellakang017.github.io/copilot-prompt-playbook` |

---

## Quick Start Checklist

- [ ] Box에 root folder 생성
- [ ] 하위 폴더 5개 생성 (`01_Planning` ~ `05_Assets`)
- [ ] `docs/` 폴더의 markdown 파일 4개를 PDF로 export
- [ ] PDF 파일을 해당 폴더에 업로드
- [ ] Website URL shortcut 생성하여 `02_Workshop Materials`에 추가
- [ ] Irene, Katie에게 Editor 권한 공유
- [ ] Dr. Sonali에게 Viewer 권한 공유 (01, 02 폴더만)
- [ ] Workshop 후: 03, 04 폴더에 결과물 추가
