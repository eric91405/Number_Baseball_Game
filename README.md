# ⚾ 숫자야구 게임 웹 애플리케이션

Flask를 사용한 웹 기반 숫자야구 게임입니다. 챗봇과 함께 즐길 수 있습니다!

## 게임 규칙

- 4자리 숫자를 맞추는 게임입니다
- 각 자리는 0부터 9까지의 숫자입니다
- 숫자는 중복될 수 없습니다
- 스트라이크(S): 위치와 숫자가 모두 맞는 경우
- 볼(B): 숫자는 맞지만 위치가 다른 경우
- 아웃: 숫자가 전혀 맞지 않는 경우

## 실행 이미지
1. 초기 시작 화면
<img width="1689" height="870" alt="스크린샷 2025-12-01 오후 6 24 31" src="https://github.com/user-attachments/assets/d1b4269f-eced-46cf-b111-7cb9773c39f9" />

3. AI 성격 선택 화면
<img width="1689" height="870" alt="스크린샷 2025-12-01 오후 6 24 39" src="https://github.com/user-attachments/assets/63d1985c-ee5b-4e1a-8b0f-dd1747592419" />

4. 인게임 실행 화면
<img width="1689" height="883" alt="스크린샷 2025-12-01 오후 6 24 56" src="https://github.com/user-attachments/assets/9cbf3831-44f1-423c-946a-b51411630e29" />

5. 턴제로 주고 받으며 게임 진행
<img width="1689" height="883" alt="스크린샷 2025-12-01 오후 6 25 15" src="https://github.com/user-attachments/assets/89e0a1d2-3b09-4243-9adb-0fe47812b2bb" />



## 실행 방법

### 1. 가상환경 설정 (선택사항)

```bash
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
```

### 2. 필요한 패키지 설치

```bash
pip install -r requirements.txt
```

### 3. 애플리케이션 실행

```bash
python app.py
```

### 4. 브라우저에서 접속

```
http://localhost:5000
```

## 프로젝트 구조

```
.
├── app.py                 # Flask 메인 애플리케이션
├── requirements.txt       # Python 패키지 의존성
├── templates/
│   └── index.html        # 메인 HTML 템플릿
└── static/
    └── css/
        └── style.css     # 스타일시트
```

## 챗봇 기능
- 게임 시작 시 자동으로 환영 메시지를 보냅니다
- 게임 진행 상황에 따라 격려 메시지를 보냅니다
- "힌트" 기능을 사용하여 상대의 숫자 1개를 알아낼 수 있습니다.
- 다양한 키워드로 대화할 수 있습니다

## 주요 기능

- 4자리 숫자야구 게임
- 실시간 결과 표시
- 게임 히스토리 기록
- 챗봇 인터페이스
- 반응형 웹 디자인
- 새 게임 시작 기능

## 기술 스택

- **Backend**: Flask (Python)
- **Frontend**: HTML, CSS, JavaScript (Vanilla)
- **스타일**: Modern CSS with Gradient Design


