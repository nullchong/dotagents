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

아직 없음.

## 외부 스킬·커맨드

| 이름 | 출처 | 설명 |
|------|------|------|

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
