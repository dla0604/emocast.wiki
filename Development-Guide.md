
---

### 2. `Development Guide`
* **Page Title:** `Development Guide`

```markdown
# Development Guide

EmoCast 프로젝트의 코드 품질 유지와 원활한 협업을 위한 개발 표준 가이드입니다.

## 📚 관련 문서
- 초기 환경 세팅 및 실행 방법: [[Getting Started]]
- 자주 발생하는 에러 및 디버깅: [[Troubleshooting]]

---

## 1. 브랜치 전략 (Feature Branch Workflow)
- `main` 브랜치는 항상 배포 및 실행 가능한 상태를 유지합니다.
- 모든 기능 개발과 버그 수정은 `main`에서 분기한 별도 브랜치에서 작업합니다.
  - `feat/<기능명>`: 새로운 기능 추가 (예: `feat/emotion-tts-pipeline`)
  - `fix/<이슈명>`: 버그 수정 (예: `fix/audio-buffer-overflow`)
  - `docs/<문서명>`: 문서 및 Wiki 관련 작업
  - `refactor/<대상>`: 기능 변경 없는 코드 구조 개선

## 2. 커밋 컨벤션 (Conventional Commits)
모든 커밋 메시지는 `<type>(<scope>): <subject>` 형식을 따릅니다.

```text
feat(tts): 감정 강도 조절 파라미터 추가
fix(api): 빈 문자열 입력 시 500 에러가 반환되는 예외 처리
docs(readme): 로컬 실행 가이드 업데이트
