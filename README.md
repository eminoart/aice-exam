# AICE Associate 코드부터 모의고사까지 실습 자료

『AICE Associate 코드부터 모의고사까지』의 데이터와 노트북입니다. 안내 화면은 https://eminoart.github.io/aice-exam/ 입니다.

**데이터는 모두 새로 만든 가상 데이터입니다.** 실제 기관이나 사람과 관계없습니다. 이 자료는 AICE 시행 기관과 관계없는 연습용입니다.

## 코랩에서 쓰기

아래 표의 링크를 누르고 맨 위 칸부터 실행합니다. 첫 칸이 이 저장소를 내려받아 `data` 폴더를 준비합니다. 고친 내용을 남기려면 파일 메뉴에서 드라이브에 사본을 저장합니다.

코랩의 라이브러리 버전은 책과 다를 수 있습니다. 그때는 소수점 값이나 표의 모양이 조금 다릅니다.

## 내 컴퓨터에서 쓰기

파이썬 3.12에서 확인했습니다. 맥에서는 `brew install libomp`를 먼저 실행합니다. 이것이 없으면 XGBoost와 LightGBM을 불러오지 못합니다.

Code 단추의 Download ZIP으로 내려받아 압축을 풀고, 그 폴더에서 실행합니다.

```
pip install -r requirements.txt notebook
jupyter notebook
```

## 이론 장

책의 코드 블록만 모았습니다. 설명은 책에 있습니다.

| 장 | 내용 | 노트북 |
|---|---|---|
| 1장 | 노트북 화면과 라이브러리 | [ch01.ipynb](ch01.ipynb) · [코랩에서 열기](https://colab.research.google.com/github/eminoart/aice-exam/blob/main/ch01.ipynb) |
| 2장 | 넘파이와 판다스 기본 | [ch02.ipynb](ch02.ipynb) · [코랩에서 열기](https://colab.research.google.com/github/eminoart/aice-exam/blob/main/ch02.ipynb) |
| 3장 | 데이터 불러오기와 품질 점검 | [ch03.ipynb](ch03.ipynb) · [코랩에서 열기](https://colab.research.google.com/github/eminoart/aice-exam/blob/main/ch03.ipynb) |
| 4장 | 선택·정렬·집계·병합 | [ch04.ipynb](ch04.ipynb) · [코랩에서 열기](https://colab.research.google.com/github/eminoart/aice-exam/blob/main/ch04.ipynb) |
| 5장 | 맷플롯립과 시본 시각화 | [ch05.ipynb](ch05.ipynb) · [코랩에서 열기](https://colab.research.google.com/github/eminoart/aice-exam/blob/main/ch05.ipynb) |
| 6장 | 상관관계와 탐색 결과 해석 | [ch06.ipynb](ch06.ipynb) · [코랩에서 열기](https://colab.research.google.com/github/eminoart/aice-exam/blob/main/ch06.ipynb) |
| 7장 | 결측값·이상값·불필요한 열 | [ch07.ipynb](ch07.ipynb) · [코랩에서 열기](https://colab.research.google.com/github/eminoart/aice-exam/blob/main/ch07.ipynb) |
| 8장 | 인코딩과 파생 변수 | [ch08.ipynb](ch08.ipynb) · [코랩에서 열기](https://colab.research.google.com/github/eminoart/aice-exam/blob/main/ch08.ipynb) |
| 9장 | 데이터 분할과 스케일링 | [ch09.ipynb](ch09.ipynb) · [코랩에서 열기](https://colab.research.google.com/github/eminoart/aice-exam/blob/main/ch09.ipynb) |
| 10장 | 머신러닝 기본 모델 | [ch10.ipynb](ch10.ipynb) · [코랩에서 열기](https://colab.research.google.com/github/eminoart/aice-exam/blob/main/ch10.ipynb) |
| 11장 | 모델 평가와 새 데이터 예측 | [ch11.ipynb](ch11.ipynb) · [코랩에서 열기](https://colab.research.google.com/github/eminoart/aice-exam/blob/main/ch11.ipynb) |
| 12장 | 앙상블 모델과 성능 개선 | [ch12.ipynb](ch12.ipynb) · [코랩에서 열기](https://colab.research.google.com/github/eminoart/aice-exam/blob/main/ch12.ipynb) |
| 13장 | 딥러닝 1: 신경망 만들기와 학습 | [ch13.ipynb](ch13.ipynb) · [코랩에서 열기](https://colab.research.google.com/github/eminoart/aice-exam/blob/main/ch13.ipynb) |
| 14장 | 딥러닝 2: 과적합 방지와 결과 비교 | [ch14.ipynb](ch14.ipynb) · [코랩에서 열기](https://colab.research.google.com/github/eminoart/aice-exam/blob/main/ch14.ipynb) |

## 모의고사

문제 노트북에는 질문과 빈 칸이 있습니다. 90분을 재고 푼 뒤 답안 노트북과 견줍니다.

| 회차 | 데이터 | 문제 | 답안 |
|---|---|---|---|
| 1회 | `mock1_library.csv` | [코랩에서 열기](https://colab.research.google.com/github/eminoart/aice-exam/blob/main/mock1.ipynb) | [코랩에서 열기](https://colab.research.google.com/github/eminoart/aice-exam/blob/main/mock1_answer.ipynb) |
| 2회 | `mock2_energy.csv` | [코랩에서 열기](https://colab.research.google.com/github/eminoart/aice-exam/blob/main/mock2.ipynb) | [코랩에서 열기](https://colab.research.google.com/github/eminoart/aice-exam/blob/main/mock2_answer.ipynb) |
| 3회 | `mock3_parcel.csv` | [코랩에서 열기](https://colab.research.google.com/github/eminoart/aice-exam/blob/main/mock3.ipynb) | [코랩에서 열기](https://colab.research.google.com/github/eminoart/aice-exam/blob/main/mock3_answer.ipynb) |
| 4회 | `mock4_camera.csv` | [코랩에서 열기](https://colab.research.google.com/github/eminoart/aice-exam/blob/main/mock4.ipynb) | [코랩에서 열기](https://colab.research.google.com/github/eminoart/aice-exam/blob/main/mock4_answer.ipynb) |
| 5회 | `mock5_bean.csv` | [코랩에서 열기](https://colab.research.google.com/github/eminoart/aice-exam/blob/main/mock5.ipynb) | [코랩에서 열기](https://colab.research.google.com/github/eminoart/aice-exam/blob/main/mock5_answer.ipynb) |
| 6회 | `mock6_pool.csv` | [코랩에서 열기](https://colab.research.google.com/github/eminoart/aice-exam/blob/main/mock6.ipynb) | [코랩에서 열기](https://colab.research.google.com/github/eminoart/aice-exam/blob/main/mock6_answer.ipynb) |
