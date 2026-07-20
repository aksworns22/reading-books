# 9장. LLM 애플리케이션 개발하기

<img width="575" height="382" alt="Pasted image 20260720093205" src="https://github.com/user-attachments/assets/bafbbf3e-cfeb-4bb0-86d2-806f4ddba612" />


환각(hallucination): 챗GPT가 거짓말을 하고 말을 지어낸다
검색 증강 생성(Retrieval Augmented Generation): 답변할 때 필요한 정보를 프롬프트와 함께 전달하는 방식
LLM캐시: LLM 추론을 줄이기 위해 이전에 같거나 비슷한 요청이 있다면 그 결과를 활용하는 방식

##  검색 증강 생성(RAG)

<img width="429" height="349" alt="Pasted image 20260720102147" src="https://github.com/user-attachments/assets/3a07241e-d764-4ed3-aa20-9d7c54a75da3" />

### 데이터 저장

1. 데이터 소스의 텍스트를 임베딩 모델을 사용해 임베딩 벡터로 변환한다.
2. 변환한 임베딩 벡터는 벡터 사이의 거리를 기준으로 검색하는 특수한 데이터베이스인 벡터 데이터베이스에 저장한다.

벡터 데이터베이스 임베딩 벡터의 저장소이고 입력한 벡터와 유사한 벡터를 찾는 기능을 제공한다.

### 실습: 라마인덱스로 RAG 구현하기

내부적으로는 세 단계를 거쳐 RAG를 수행한다.
1. VectorIndexRetriever 클래스를 사용해 벡터 데이터베이스에서 검색하는 retriever를 만든다.
2. 검색 결과를 사용자 요청과 통합하기 위해 get_response_synthesizer() 함수를 사용해 프롬프트를 통합할 때 사용할 response_synthesizer를 만든다.
3. RetrieverQueryEngine 클래스에 앞서 생성한  retriever와 response_synthesizer를 전달해 검색 증강 생성을 한 번에 수행하는 query_engine을 생성한다.

## LLM 캐시

LLM을 통해 생성을 수행하는 작업은 시간과 비용이 많이 든다.
- 상업용 API를 사용할 경우 입력 프롬프트의 토큰 수와 생성하는 토큰 수에 따라 비용이 발생한다.
- 텍스트를 생성할 때 걸리는 시간만큼 사용자는 응답을 기다려야 한다.

LLM 캐시: LLM 추론을 수행할 때 사용자의 요청과 생성 결과를 기록하고 이후에 동일하거나 비슷한 요청이 들어오면 새롭게 텍스트를 생성하지 않고 이전의 생성 결과를 가져와 바로 응답함으로써 LLM 생성 요청을 줄인다.

### LLM 캐시 작동 원리

<img width="454" height="239" alt="image" src="https://github.com/user-attachments/assets/7bd3e477-21f7-43f7-8ff7-cb36082f1d7d" />

LLM 캐시는 크게 두 가지 방식으로 나눌 수 있다.
1. 일치 캐시: 문자열 그대로 동일한 지 판단
2. 유사 검색 캐시: 문자열을 임베딩 모델을 통해 변환한 임베딩 벡터를 비교

<img width="356" height="264" alt="Pasted image 20260720123203" src="https://github.com/user-attachments/assets/a20f9c45-f582-4781-ad14-ae35136cca58" />


## 데이터 검증

이전의 AI 서비스와 달리 생성형 AI 서비스의 경우 사용자의 요청이 다양하고 그만큼 LLM의 생성 결과도 예측하기 어렵다.
- 안정적으로 LLM을 활용한 애플리케이션을 운영하기 위해선 그림 9.14와 같이 사용자의 요청 중에 적절하지 않은 요청에는 응답하지 않고 B와 C에서 검색 결과나 LLM의 생성 결과에 적절하지 않은 내용이 포함됐는지 확인하는 절차가 필요하다.

<img width="359" height="284" alt="Pasted image 20260720130200" src="https://github.com/user-attachments/assets/cc422137-c524-4cf9-b366-eda14ef1aa6d" />


### 데이터 검증 방식

데이터 검증: 벡터 검색 결과나 LLM 생성 결과에 포함되지 않아야 하는 데이터를 필터링하고 답변을 피해야 하는 요청을 선별함으로써 LLM 애플리케이션이 생성한 텍스트로 인해 생길 수 있는 문제를 줄이는 방법

## 데이터 로깅

모든 서비스에는 로깅이 필요하지만 특히 LLM 애플리케이션의 경우 입력이 동일해도 출력이 달라질 수 있기 때문에 어떤 입력에서 어떤 출력을 반환했는지 반드시 기록해야 한다.
- 로깅은 서비스 운영을 위해서도 필요하지만 애플리케이션 개선과 고도화에도 사용할 수 있다.
