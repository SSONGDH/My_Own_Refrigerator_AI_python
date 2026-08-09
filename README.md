# My Own Refrigerator AI

냉장고 속 식재료를 입력하면 만들 수 있는 레시피를 추천하고, 선택한 레시피의 조리법과 영양 정보를 제공하는 Flask 기반 추천 API입니다.

레시피의 식재료 정보를 TF-IDF로 벡터화한 뒤 K-Means로 비슷한 레시피를 군집화합니다. 사용자가 입력한 식재료와 가까운 군집에서 재료 일치도가 높은 레시피를 찾아 최대 10개까지 추천합니다.

## 주요 기능

- 보유 식재료를 이용한 레시피 추천
- 입력 재료와 레시피 재료의 일치 개수 제공
- 요리 종류와 해시태그 제공
- 선택한 레시피의 전체 재료 및 단계별 조리법 조회
- 열량, 탄수화물, 단백질, 지방, 나트륨 정보 제공
- 나트륨을 줄일 수 있는 조리 팁 제공

## 추천 흐름

```text
사용자 식재료 입력
        ↓
TF-IDF 벡터 변환
        ↓
K-Means로 유사 레시피 군집 탐색
        ↓
군집 내 식재료 일치 개수 계산
        ↓
상위 레시피 최대 10개 반환
```

> 모델은 별도의 사전 학습 파일을 사용하지 않으며, 애플리케이션이 시작될 때 레시피 데이터를 바탕으로 TF-IDF 벡터와 K-Means 모델을 생성합니다.

## 기술 스택

- Python
- Flask
- pandas
- scikit-learn
- TF-IDF
- K-Means Clustering

## 프로젝트 구성

```text
.
├── recipe_recommender.py               # 데이터 전처리, 추천 모델, Flask API
├── recipes_dataset_revise_final.csv    # 애플리케이션에서 사용하는 레시피 데이터
├── recipes_dataset_revise_final.xlsx   # 수정 레시피 데이터
├── recipes_dataset_original.xlsx       # 원본 레시피 데이터
├── ingredients_dataset_final.csv       # 식재료 및 소비기한 데이터
└── ingredients_dataset_final.xlsx      # 식재료 데이터 Excel 파일
```

현재 추천 API는 `recipes_dataset_revise_final.csv`를 사용합니다. 식재료 소비기한 데이터는 저장소에 포함되어 있지만 아직 추천 기능과 연결되어 있지 않습니다.

## 설치 및 실행

### 1. 저장소 복제

```bash
git clone https://github.com/SSONGDH/My_Own_Refrigerator_AI.git
cd My_Own_Refrigerator_AI
```

### 2. 가상 환경 생성 및 활성화

Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

macOS/Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. 패키지 설치

```bash
pip install Flask pandas scikit-learn
```

### 4. 서버 실행

```bash
python recipe_recommender.py
```

서버는 기본적으로 `http://localhost:5000`에서 실행됩니다.

> 데이터 파일을 상대 경로로 불러오므로 `recipes_dataset_revise_final.csv`가 있는 프로젝트 루트에서 서버를 실행해 주세요.

## API

### 레시피 추천

`POST /recommend`

보유한 식재료를 쉼표로 구분한 문자열로 전달합니다.

요청 예시:

```bash
curl -X POST http://localhost:5000/recommend \
  -H "Content-Type: application/json" \
  -d '{"ingredients":"토마토, 달걀"}'
```

응답 예시:

```json
[
  {
    "recipeId": "449",
    "recipeName": "샐러드돈가스",
    "matchCount": 2,
    "dishType": "반찬",
    "hashtag": "돼지등심"
  }
]
```

### 레시피 상세 조회

`GET /details/{recipeId}`

요청 예시:

```bash
curl http://localhost:5000/details/28
```

응답 예시:

```json
{
  "allIngredients": "연두부 | 75g, 칵테일새우 | 20g, 달걀 | 30g",
  "cookingSteps": [
    "1. 재료를 손질합니다.",
    "2. 준비한 재료를 순서대로 조리합니다.",
    "3. 그릇에 담아 완성합니다."
  ],
  "nutrition": {
    "kcal": 220.0,
    "carbohydrate": 3.0,
    "protein": 14.0,
    "fat": 17.0,
    "sodium": 99.0
  },
  "sodiumTip": "레시피에 맞는 나트륨 저감 팁"
}
```

## 사용 시 참고 사항

- `ingredients`는 배열이 아닌 쉼표로 구분한 문자열이어야 합니다.
- 입력한 재료가 없으면 `400 Bad Request`를 반환합니다.
- 조건에 맞는 레시피가 없으면 빈 배열을 반환합니다.
- 존재하지 않는 레시피 ID를 조회하면 `404 Not Found`를 반환합니다.
- 재료 추천은 동의어 또는 형태소 분석이 아닌 문자열 부분 일치 방식으로 계산됩니다.
- 현재 실행 방식은 Flask 개발 서버를 사용하므로 운영 환경에서는 별도의 WSGI 서버 구성이 필요합니다.

## 데이터

레시피 데이터에는 레시피명, 요리 종류, 재료, 조리 순서, 영양 정보와 나트륨 저감 팁이 포함되어 있습니다. 애플리케이션은 이 중 재료 정보를 전처리하여 추천 모델을 구성하고, 나머지 정보를 API 응답으로 제공합니다.

## 향후 개선 방향

- 식재료 소비기한 데이터와 추천 기능 연동
- 재료 동의어 및 자연어 정규화 지원
- 모델과 벡터 데이터 저장을 통한 서버 시작 시간 단축
- 예외 처리와 요청 데이터 검증 강화
- 의존성 및 배포 환경 명세 추가
- 자동화 테스트와 운영용 서버 구성
