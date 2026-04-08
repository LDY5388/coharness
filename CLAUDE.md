@AGENTS.md

# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project: CoHarness

AI co-founder SaaS — harness-engineered startup companion for entrepreneurs worldwide.
"Your AI co-founder that never forgets."

## Planning Documents (Google Drive)

All planning docs are in: `~/Library/CloudStorage/GoogleDrive-dtsy5891@gmail.com/내 드라이브/Project/CoHarness/`

- `PROGRESS.md` — 진행 로그 (최신이 위)
- `01_research/competitor_analysis.md` — 경쟁사 분석
- `02_planning/mvp_definition.md` — MVP 기능 정의
- `02_planning/business_model.md` — 비즈니스 모델 (Freemium $0/$12/$29/$49)
- `02_planning/tech_stack.md` — 기술 스택 상세
- `02_planning/roadmap.md` — 전체 로드맵 (4 Phase, 5월 중순 출시 목표)

## Tech Stack

- **Next.js 16** (App Router, TypeScript)
- **Tailwind CSS v4 + shadcn/ui**
- **Supabase** (PostgreSQL + Auth + Storage)
- **Claude API** (AI engine)
- **Stripe** (payments)
- **Vercel** (deployment)

## Development Commands

```bash
npm run dev      # 개발 서버 (http://localhost:3000)
npm run build    # 프로덕션 빌드
npm run lint     # ESLint
```

## Current Status

- Phase 1 (개발), Day 1 complete
- M1 ✅ 프로젝트 세팅 완료
- Next: Day 2 — Supabase 프로젝트 생성 + DB 스키마 + Auth 연동

## Architecture (MVP v1)

```
Frontend: Next.js App Router (src/app/)
  /           — 랜딩 페이지
  /chat       — AI 대화 (메인 기능)
  /dashboard  — 진행 현황
  /auth       — 로그인/가입

Backend: Next.js API Routes (src/app/api/)
  /api/chat   — Claude API 연동
  /api/memory — 하네스 메모리 CRUD
  /api/stripe — 결제 웹훅

DB: Supabase (PostgreSQL)
  users, projects, conversations, memory, documents
```

## Key Design Decisions

- 하네스 메모리: 대화에서 결정사항/맥락 자동 추출 → DB 저장 → 다음 세션에 자동 로드
- UX: 깔끔 + 현대적 + "young and rich" 바이브. 다크모드 기본.
- 글로벌 서비스: 영어 우선, 다국어 확장 예정

## Language

- Code & commits: English
- 대화 & 문서: Korean preferred
