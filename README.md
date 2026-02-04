# create-worktree

Git worktree를 단일 명령어로 생성하고, 환경 변수 파일 복사, 포트 충돌 방지를 위한 랜덤화, 초기 셋업 명령어 실행까지 한 번에 자동화하는 셸 스크립트이다.

## 주요 특징

- **원스톱 생성**: `feature/<name>` 브랜치와 `.worktrees/<name>/` 디렉토리를 동시에 생성한다.
- **환경 설정 자동화**: 프로젝트 필수 환경 파일(`.env`, `.envrc` 등)을 새 워크트리로 자동 복사한다.
- **포트 충돌 방지**: `.env` 내의 포트 번호를 자동으로 랜덤 변경하여, 여러 워크트리를 동시에 띄워도 포트가 겹치지 않는다.
- **유연한 커스텀**: `.worktree.conf` 파일을 통해 프로젝트별로 복사할 파일과 실행 명령어를 설정할 수 있다.
- **Zero Config 지원**: 설정 파일이 없어도 루트의 `.env`, `.envrc`를 기본으로 복사하며 동작한다.

## 사용법

```bash
bash scripts/create_worktree.sh <feature-name>
```

```bash
# 예시: 사용자 인증(user-auth) 기능 개발 시
bash scripts/create_worktree.sh user-auth

# 실행 결과:
#   브랜치 생성: feature/user-auth
#   경로 생성: .worktrees/user-auth/
```

## 설정 (Configuration)

리포지토리 루트에 `.worktree.conf` 파일을 배치하여 동작을 최적화할 수 있다.

```bash
# 복사할 환경 변수 파일 목록
ENV_FILES=(
  ".env"
  ".envrc"
  "services/api/.env"
)

# .env 파일 내에서 랜덤하게 바꿀 포트 변수명
PORT_VARS=(
  "PORT"
  "API_PORT"
)

# 워크트리 생성 직후 실행할 명령어 (비워두면 스킵)
SETUP_COMMAND="make setup"
```

구체적인 템플릿은 `.worktree.conf.example` 파일을 참고하자.

### 설정 파일이 없는 경우

`.worktree.conf`가 없어도 기본적으로 동작합니다. 이 경우 루트 디렉토리의 `.env`와 `.envrc`만 복사되며, 포트 랜덤화나 추가 셋업 명령어는 실행되지 않는다.

## Claude Code 스킬로 활용

이 스크립트는 [Claude Code](https://claude.com/claude-code)의 커스텀 스킬로 등록하여 사용할 수 있다. `.claude/skills/create-worktree/`경로에 심볼릭 링크를 걸거나 파일을 복사하여 배치하자.

자세한 설정법은 [SKILL.md](SKILL.md)에서 확인하실 수 있습니다.

## worktree 삭제

```bash
git worktree remove .worktrees/<feature-name>
```

## 라이선스

[MIT](LICENSE)

## 작성자
gaebalai by JAEWOO, KIM(MDRules Dev.)