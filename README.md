# agent-toolkit

AI 에이전트용 스킬·커맨드 모음. 직접 만든 것과 외부 출처 링크를 함께 정리함.

## 구조

```
skills/     # 스킬 (폴더마다 SKILL.md)
commands/   # 슬래시 커맨드 (.md)
```

## 스킬

| 이름 | 설명 |
|------|------|
| [start-nullchong](skills/start-nullchong/SKILL.md) | 한국어 실무형 응답 규칙 (개조식 명사형, 간결한 답변) |
| [init-nullchong](skills/init-nullchong/SKILL.md) | 커밋 시 PRD 업데이트, 한글 gitmoji 커밋, push·비밀값 커밋 금지 |

## 커맨드

| 이름 | 설명 |
|------|------|
| [re-claude](commands/re-claude.md) | 현재 세션을 이어서 실행하는 `claude --resume` 명령어 출력 (Windows, macOS, Linux) |

## 외부 스킬·커맨드

| 이름 | 출처 | 설명 |
|------|------|------|
| i-have-adhd | [ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd) | ADHD 독자용 출력 형식 (다음 행동 먼저, 단계 번호, 곁가지 억제). `/i-have-adhd`로 켬 |
| ponytail | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | 과잉 설계 방지, 가장 단순한 해법 강제 (YAGNI, 표준 라이브러리 우선). `/ponytail`로 수준 조절 |
| humanize-korean | [epoko77-ai/im-not-ai](https://github.com/epoko77-ai/im-not-ai) | AI가 쓴 한글의 AI 티 제거 윤문. `/humanize-scan`으로 진단만 가능 |
| aside-browser | [Aside](https://aside.com) | 로그인된 내 브라우저를 Aside CLI로 조작 (리서치, 스크린샷, QA) |
| grill-me | [mattpocock/skills](https://github.com/mattpocock/skills) | 계획이나 설계를 끈질긴 질문으로 다듬는 인터뷰. `/grill-me`로 시작 |

## 설치 (Claude Code)

https
```bash
git clone https://github.com/nullchong/dotagents.git
```

ssh
```bash
git clone git@github.com:nullchong/dotagents.git
```


- 전역: `skills/<이름>` 폴더를 `~/.claude/skills/`에 복사
- 프로젝트: `<프로젝트>/.claude/skills/`에 복사
- 커맨드: `.md` 파일을 `~/.claude/commands/`에 복사
