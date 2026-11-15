
---

### 3. `Troubleshooting`
* **Page Title:** `Troubleshooting`

```markdown
# Troubleshooting

EmoCast 설치, 실행 및 개발 과정에서 자주 발생하는 문제와 해결 방법을 정리한 문서입니다.

## 📚 관련 문서
- 기본 설치 및 실행 절차: [[Getting Started]]
- 브랜치·커밋 규칙 및 테스트 방법: [[Development Guide]]

---

## 1. 가상환경 패키지 설치 오류 (`pip install` 실패)
- **증상:** 특정 오디오 처리 라이브러리나 PyTorch 의존성 설치 중 빌드 에러가 발생합니다.
- **원인:** 로컬 Python 버전이 호환되지 않거나 `pip` 버전이 오래된 경우 발생합니다.
- **해결 방법:**
  1. [[Getting Started]]에 명시된 Python 버전(3.10+)인지 확인합니다.
  2. `pip`를 최신 버전으로 업그레이드한 후 재설치합니다.
     ```bash
     python -m pip install --upgrade pip
     pip install -r requirements.txt
     ```

## 2. 모델 파일 경로 인식 실패 (`FileNotFoundError`)
- **증상:** 실행 시 `MODEL_PATH`에서 가중치 파일을 찾을 수 없다는 오류가 발생합니다.
- **원인:** `.env` 파일이 누락되었거나 상대 경로 기준 위치가 다릅니다.
- **해결 방법:**
  - 프로젝트 루트 경로에서 실행하고 있는지 확인하고, `.env` 내 `MODEL_PATH`가 실제 모델 디렉토리와 일치하는지 점검합니다.

## 3. Feature 브랜치 PR 병합 시 충돌(Conflict) 발생
- **증상:** PR 생성 후 `main` 브랜치와 충돌이 감지되어 병합 버튼이 비활성화됩니다.
- **해결 방법:**
  ```bash
  git checkout main
  git pull origin main
  git checkout feat/your-branch-name
  git merge main
  # 충돌 파일 수정 후 커밋 및 푸시
  git add .
  git commit -m "chore: resolve merge conflict with main"
  git push origin feat/your-branch-name
