---
name: init-nullchong
description: 현재 디렉토리에 프로젝트 작업 규칙 CLAUDE.md 생성. 커밋 시 PRD 업데이트, 한글 gitmoji 커밋, push 금지, 비밀값 커밋 금지, 명시적 지시 전 코드 작성 금지, 구조지도 최신화 규칙 포함.
---

# init-nullchong

실행 시 현재 작업 디렉토리에 아래 템플릿으로 `CLAUDE.md` 생성.

## 절차

1. 현재 디렉토리에 `CLAUDE.md` 존재 여부 확인
   - 없음: 템플릿으로 새로 생성
   - 있음: 덮어쓰지 않음. 템플릿 중 빠진 섹션만 추가
2. `## 구조지도` 섹션은 현재 디렉토리 구조를 실제로 확인해 작성 (`.git`, `node_modules` 등 제외, 주요 폴더·파일과 한 줄 역할)
3. 완료 응답: `CLAUDE.md 생성 완료` (기존 파일에 추가했으면 `CLAUDE.md 업데이트 완료`)

## 템플릿

````markdown
# CLAUDE.md

## 커밋 요청 시 절차

1. `docs/PRD.md` 업데이트 (아래 범위 기준)
2. 아래 구조지도가 최신이 아니면 업데이트
3. 한글로 commit
4. 완료 응답: `PRD 업데이트 및 커밋 완료`
5. 오류 발생 시 해결 여부도 함께 보고

## PRD 업데이트 범위

- 이번 커밋으로 충족된 마일스톤 완료 기준 체크박스 → `[x]`
- 명세(요구사항) 변경 시 문서 버전 올리고 변경 이력에 한 줄 추가
- 해당 사항 없으면 PRD 수정하지 않음

## 커밋 메시지

- 형식: `gitmoji 한글 제목` (예: `💄 스타일 수정`, `✨ 새로운 기능`)
- Conventional Commits 타입 접두어(`feat:`, `style:` 등) 붙이지 말 것. `💄 style: 스타일 수정` ❌
- 변경 성격에 맞는 gitmoji 사용
- PowerShell here-string(`@'...'@`) 사용 금지. 변수에 담아 사용:

```powershell
$msg = "✨ 제목`n`n- 항목1`n- 항목2"; git commit -m $msg
```

## 금지 사항

- `git push` 금지
- 사용자의 명시적 지시 전 코드 작성 금지 (PRD 상태 참고)
- 비밀값 저장소 반입 금지: 서비스 계정 키, OAuth 시크릿, 웹훅 URL, 세션 키, Turnstile 시크릿, `.env`
- `.gitignore`를 가장 먼저 생성

## 구조지도

(현재 디렉토리 구조로 작성)
````
