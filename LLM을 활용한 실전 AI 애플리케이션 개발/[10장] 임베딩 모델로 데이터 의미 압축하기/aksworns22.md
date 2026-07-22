# 10장. 임베딩 모델로 데이터 의미 압축하기

## 텍스트 임베딩 방식

텍스트 임베딩(문장 임베딩): 여러 문장의 텍스트를 임베딩 벡터로 변환하는 방식
- 임베딩: 데이터의 의미를 압축한 숫자 배열

원핫 인코딩(one-hot encoding)
- ex) 학교 - [1, 0, 0], 공부 - [0, 1, 0], 운동 - [0, 0, 1]
- 원핫 인코딩은 데이터 사이에 의도하지 않은 관계가 담기는 걸 방지한다는 장점이 있지만, 충분히 관련이 있는 단어 사이의 관계도 표현할 수 없다는 치명적인 단점이 있다.

백오브워즈(bag of words)
- 비슷한 단어가 많이 나오면 비슷한 문장 또는 문서라는 가정을 활용해 문서를 숫자로 변환하는 방식으로 단어의 순서와 관계없이 해당 문서에 등장한 단어와 그 등장 횟수를 집계한다.
- 문제점: 어떤 단어가 많이 나왔다고 해서 문서의 의미를 파악하는 데 크게 도움이 되지 않는 경우가 있다는 점이다.

TF-IDF(Term Frequency-Inverse Document Frequency)
- $TF-IDF(w) = TF(w) \times log{(N/DF(w))}$
	- TF(w)는 특정 문서에서 특정 단어 w가 등장한 횟수
	- DF(w)는 특정 단어 w가 등장하는 문서의 수

워드투백(word2vec)
- 단어가 '함께 등장하는 빈도' 정보를 활용해 단어의 의미를 압축하는 단어 임베딩 방법
- 주변 단어로 가운데 단어를 예측하는 방식(CBOW) + 중간 단어로 주변 단어를 예측하는 방식(스킵 그램) 으로 모델을 학습시킨다.

<img width="850" height="516" alt="image" src="https://github.com/user-attachments/assets/90e49663-b3da-4d7f-b0e0-f962e66d2917" />


## 문장 임베딩 방식

여러 단어가 합쳐진 문장을 임베딩 벡터로 변환하는 방법

BERT 모델: 트랜스포머 인코더 구조를 활용해 입력 문장을 문장 임베딩으로 변환하는 데 있어 뛰어난 성능
- 바이 인코더(bi-encoder) 방식
- 교차 인코더(cross-encoder) 방식

<img width="812" height="454" alt="image" src="https://github.com/user-attachments/assets/35777161-86c8-4019-869a-8b7109a9d149" />


교차 인코더는 모든 문장 조합에 대해 유사도를 계산해야 가장 유사한 문장을 검색할 수 있어 확장성이 떨어진다.
- 바이 인코더 방식은 어떻게 교차 인코더 방식의 계산량 문제를 해결하는 걸까?

<img width="684" height="530" alt="image" src="https://github.com/user-attachments/assets/157bda69-3792-42d6-aad6-c9646ef363d7" />


### 바이 인코더 모델 구조

<img width="614" height="588" alt="image" src="https://github.com/user-attachments/assets/4eb6160a-9868-4fcc-8e6c-193f35e6313e" />


## 검색 방식을 조합해 성능 높이기

키워드 검색: 의미 검색과 달리 동일한 키워드가 많이 포함될수록 유사도를 높게 평가하는 검색 방식
- 의미 검색과 서로 반대의 장점과 단점을 갖는다.

하이브리드 검색(bybrid search): 의미 검색과 키워드 검색의 단점을 보안하기 위해 두 검색 방식을 조합.
- BM25: 대표적인 키워드 검색 방식

### BM25

BM25는 TF-IDF와 유사한 통계 기반 스코어링 방법으로 TF-IDF에 문서의 길이에 대한 가중치를 추가한 알고리즘
- 일래스틱서치(Elasticsearch)의 기본 알고리즘으로 사용됨.

<img width="678" height="162" alt="image" src="https://github.com/user-attachments/assets/cd54d1bf-f71e-49f3-b2fa-91be8de50c54" />


- 식의 왼쪽 부분: TF-IDF의 문서 빈도(Inverted Document Frequency) 부분으로 특정 단어($q_i$)가 전체 문서에서 얼마나 자주 등장했는지를 나타냄.
- 오른쪽이 단어 빈도(Term Frequency)에 대응되는 부분으로 특정 문서($D$) 내에서 특정 단어가 얼마나 많이 등장했는지를 나타낸다.
- $avgdl$은 전체 문서의 평균 길이, $k_1$과 $b$는 개발자가 선택할 수 있는 설정값.

<img width="980" height="186" alt="image" src="https://github.com/user-attachments/assets/e5a1242e-0234-4979-9149-213cae82ff09" />


- $n(q_i)$는 쿼리 단어의 토큰 $q_i$가 등장한 문서의 수
- $N$은 전체 문서의 수
- 만약 모든 문서에 등장하는 토큰이라면 IDF 부분은 최소값, 적게 등장하면  IDF가 커진다.

<img width="974" height="234" alt="image" src="https://github.com/user-attachments/assets/833c9170-e396-40b8-8a74-0160ed1b4d50" />


- $k_1$은 단어 빈도에 대한 포화 효과를 주는 하이퍼파라미터
- $f(q_i, D)$가 아무리 커져도 A 부분은 $K_1 + 1$로 가까워지기만 한다 → 무한정 커지지 않기 때문에 단어 빈도에 대한 포화 효과(saturation)

<img width="1038" height="366" alt="image" src="https://github.com/user-attachments/assets/aaecb853-836e-4c07-ab50-b60083b31b97" />

### 상호 순위 조합(Reciprocal Rank Fusion)

하이브리드 검색을 위해서는 통계 기반 점수와 임베딩 유사도 점수를 하나로 합쳐야 한다. 하지만 점수마다 분포가 다르기 때문에 두 점수를 그대로 더하면 둘 중 하나의 영향을 더 크게 반영하게 된다.
- 이를 해결하기 위해 상호 순위 조합(Reciprocal Rank Fusion - RRF)을 사용한다.

<img width="802" height="412" alt="image" src="https://github.com/user-attachments/assets/478dbf27-da40-43f5-9c94-6159bc8a61c3" />

- $1 / (k +$ 순위$)$ → $k$는 조절 가능한 인자
- 순위에 들지 못했다면 0점으로 계산
