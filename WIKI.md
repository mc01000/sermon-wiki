# 칼렙의 설교 위키 — 운영 규칙

개인 LLM Wiki와 완전히 별도인 설교 전용 위키다. 별도 GitHub 비공개 저장소와 별도 Muse 공간(Space)으로 운영한다.

## 원칙

- **Markdown 파일이 원본(source of truth)이다.** Muse 공간은 뷰어이자 거울(mirror)이다.
- **Obsidian 호환을 유지한다.** `[[위키링크]]`, YAML frontmatter, 일반 Markdown만 사용한다. 이 폴더를 그대로 Obsidian 볼트로 열 수 있어야 한다.
- **원본은 수정하지 않는다.** `raw/` 아래 파일은 읽기 전용으로 취급한다. 정정·해석은 `wiki/` 페이지에 기록한다. (전사 확인 사항처럼 칼렙이 확정해 준 정정은 정리본과 위키 페이지 양쪽에 반영한다.)
- **설교 정리 스킬 규칙을 따른다.** 내용 소실·임의 추가 금지, 개조식 정리, 마지막 기도문 원문 보존.

## 구조

```text
sermon-wiki/
├── raw/            # 원본 자료 (수정 금지)
│   ├── inbox/      # 아직 분류하지 않은 자료
│   ├── notes/      # 설교 정리본 원본
│   └── assets/     # 이미지 등 첨부
├── wiki/           # LLM이 작성·유지하는 페이지
│   ├── index.md    # 전체 목록 (모든 작업 후 갱신)
│   ├── log.md      # 작업 기록 (append-only)
│   ├── overview.md # 위키 전체 개요
│   ├── sermons/    # 설교 페이지와 허브 [[설교 위키]]
│   ├── entities/   # 본문 성경 책·인물·장소 페이지
│   └── concepts/   # 반복 주제 개념 페이지
├── outputs/        # 산출물
└── WIKI.md         # 이 규칙 문서
```

## 페이지 형식

```yaml
---
title: 페이지 제목
type: sermon | entity | concept | overview
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources:
  - raw/notes/파일명.md
tags: []
aliases: []
status: draft | active | stale
book: 본문 성경 책 (설교 페이지만)
---
```

## 설교 ingest 절차

1. 설교 녹음을 전사한다.
2. 설교 정리 스킬(`sermon-transcript-organizer`) 규칙으로 정리한다: 내용 소실·임의 추가 금지, 중심 목적·핵심 논지 구조의 개조식, 마지막 기도문은 `### [원문 보존] 마지막 기도문` 아래 원문 그대로 보존.
3. 정리본 원본은 `raw/notes/YYYY-MM-DD-책-제목-정리본.md`에 보존한다.
4. 위키 페이지는 `wiki/sermons/제목.md`에 두고 frontmatter `type: sermon`, `book:`(본문 성경 책)을 적는다.
5. 본문 책 페이지(`wiki/entities/책이름.md`)의 설교 목록에 링크를 추가하고, 반복 주제는 `wiki/concepts/` 개념 페이지로 연결한다.
6. 허브 [[설교 위키]] 목록, `wiki/index.md`, `wiki/log.md`를 갱신한다.
7. 설교 위키 공간에 동기화하고, GitHub 저장소에도 반영한다.

## 동기화 (Obsidian / GitHub)

- 이 폴더 자체가 Obsidian 볼트다.
- GitHub 비공개 저장소 `mc01000/sermon-wiki`가 중심 저장소다. 저장소 루트 = 이 폴더.
- 양쪽에서 수정할 수 있으므로 동기화 전후 충돌 여부를 확인하고 한쪽을 임의로 덮어쓰지 않는다.
