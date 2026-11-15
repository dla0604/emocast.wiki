# Getting Started

**EmoCast**는 텍스트의 감정 맥락을 분석하여 자연스러운 음성으로 합성하는 AI 기반 감정 TTS(Text-to-Speech) 서비스입니다.

## 📚 관련 문서
- 개발 규칙 및 협업 워크플로우: [[Development Guide]]
- 설치 및 실행 중 오류 해결: [[Troubleshooting]]

---

## 1. 사전 요구사항 (Prerequisites)
- Python 3.10 이상
- Git
- (선택) GPU 가속을 위한 CUDA 환경

## 2. 설치 방법 (Installation)

```bash
# 1. 저장소 클론
git clone [https://github.com/dla0604/emocast.git](https://github.com/dla0604/emocast.git)
cd emocast

# 2. 가상환경 생성 및 활성화
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# 3. 의존성 패키지 설치
pip install -r requirements.txt