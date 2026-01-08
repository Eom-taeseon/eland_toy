# Eland_AI_Toy

## 📌 프로젝트 소개

이랜드 공식 홈페이지의 상품 정보를 활용한 AI 챗봇 시스템입니다. RAG(Retrieval-Augmented Generation) 기술과 AI Agent를 통해 사용자가 텔레그램을 통해 상품 정보를 자연스럽게 조회할 수 있습니다.

## 🎯 주요 기능

- 이랜드 공식 홈페이지 상품 데이터 자동 수집
- 벡터 데이터베이스를 활용한 의미 기반 검색
- LLM 기반 자연어 응답 생성
- 텔레그램 챗봇을 통한 편리한 접근성

## 🛠 기술 스택

### 데이터 수집 및 저장
- **Web Crawling**: Python (BeautifulSoup, Selenium 등)
- **Database**: PostgreSQL
- **DB Client**: DBeaver

### 데이터 처리 및 검색
- **Vector Database**: Elasticsearch (ELK Stack)
- **Vector Embedding**: BGE-M3

### AI/ML
- **LLM API**: ChatGPT API, Claude API
- **AI Framework**: LangChain

### 인터페이스
- **Chatbot**: Telegram Bot API

## 📊 시스템 아키텍처

```
1. 데이터 수집
   └─ 이랜드 공식 홈페이지 크롤링
      └─ PostgreSQL 저장

2. 데이터 벡터화
   └─ ELK Stack을 통한 벡터 임베딩
      └─ Vector Database 구축

3. RAG 시스템
   └─ 사용자 질의 → Vector Search
      └─ 관련 문서 검색
         └─ LLM API (ChatGPT/Claude)
            └─ 답변 생성

4. AI Agent (LangChain)
   └─ 질의 분석 및 최적화
      └─ 멀티스텝 추론
         └─ 답변 품질 개선

5. 사용자 인터페이스
   └─ Telegram Chatbot
      └─ 실시간 상품 정보 제공
```

## 📁 프로젝트 구조

```
eland_toy/
├── crawler/              # 웹 크롤링 모듈
│   ├── eland_crawler.py
│   └── config.py
├── database/             # 데이터베이스 관련
│   ├── models.py
│   └── db_connection.py
├── elk/        # ELK 벡터화 모듈
│   ├── elasticsearch_setup.py
│   └── vector_indexing.py
├── rag/                  # RAG 시스템
│   ├── retriever.py
│   ├── llm_handler.py
│   └── prompt_templates.py
├── agent/                # AI Agent (LangChain)
│   ├── agent_setup.py
│   └── tools.py
├── chatbot/         # 텔레그램 봇
│   ├── bot.py
│   └── handlers.py
├── requirements.txt
├── .env.example
└── README.md
```

## 🚀 시작하기

### 필수 요구사항

- Python 3.8+
- PostgreSQL 12+
- Elasticsearch 8.0+
- Telegram Bot Token
- ChatGPT API Key 또는 Claude API Key

### 설치 방법

1. 저장소 클론
```bash
git clone https://github.com/Eom-taeseon/eland_toy.git
cd eland_toy
```

2. 가상환경 생성 및 활성화
```bash
conda activate eland_toy
```

3. 필요한 패키지 설치
```bash
pip install -r requirements.txt
```

4. 환경 변수 설정
```bash
cp .env.example .env
# .env 파일을 열어 필요한 API 키 및 데이터베이스 정보 입력
```

5. PostgreSQL 데이터베이스 생성
```sql
CREATE DATABASE eland_ai_toy;
```

6. Elasticsearch 실행
```bash
# Elasticsearch 설치 및 실행
```

### 실행 방법

1. 데이터 크롤링
```bash
python crawler/eland_crawler.py
```

2. 데이터 벡터화
```bash
python vectorization/elasticsearch_setup.py
```

3. 텔레그램 봇 실행
```bash
python telegram_bot/bot.py
```

## 📝 사용 예시

텔레그램에서 봇을 검색하고 다음과 같이 질문할 수 있습니다:

```
사용자: "겨울 재킷 추천해줘"
봇: [관련 상품 정보와 함께 맞춤형 답변 제공]

사용자: "50만원 이하 코트 있어?"
봇: [가격대별 코트 정보 제공]
```

## 🔧 주요 설정

### .env 파일 예시
```
# Database
POSTGRES_HOST=localhost
POSTGRES_PORT=5432
POSTGRES_DB=eland_ai_toy
POSTGRES_USER=your_user
POSTGRES_PASSWORD=your_password

# Elasticsearch
ES_HOST=localhost
ES_PORT=9200

# LLM API
OPENAI_API_KEY=your_openai_key
CLAUDE_API_KEY=your_claude_key

# Telegram
TELEGRAM_BOT_TOKEN=your_bot_token
```

## 🎯 향후 계획

- [ ] 상품 이미지 검색 기능 추가
- [ ] 사용자 선호도 학습 기능
- [ ] 다국어 지원
- [ ] 웹 인터페이스 개발
- [ ] 실시간 재고 확인 기능

## 📚 참고 자료

- [LangChain Documentation](https://python.langchain.com/)
- [Elasticsearch Vector Search](https://www.elastic.co/guide/en/elasticsearch/reference/current/knn-search.html)
- [Telegram Bot API](https://core.telegram.org/bots/api)
- [OpenAI API](https://platform.openai.com/docs/)
- [Claude API](https://docs.anthropic.com/)

## ⚠️ 주의사항

- 본 프로젝트는 교육 및 학습 목적의 toy project입니다.
- 웹 크롤링 시 해당 웹사이트의 robots.txt와 이용약관을 준수해야 합니다.
- API 키는 절대 공개 저장소에 업로드하지 마세요.
- 상업적 사용을 위해서는 별도의 라이선스 검토가 필요합니다.

## 📄 라이선스

이 프로젝트는 개인 학습 목적으로 제작되었습니다.

## 👤 작성자

Eom-taeseon

---

**Note**: 이 프로젝트는 실습을 위한 toy project이며, 실제 서비스 환경에서 사용하기 위해서는 추가적인 보안, 성능 최적화, 에러 처리 등이 필요합니다.
