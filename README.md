# 서울시 공공자전거 대여량 분석 및 머신러닝 기반 수요 예측
박형규 · AI and Data Analysis Practice

[한국어 튜토리얼](https://hashphk.github.io/Ride/) · [실행 결과가 포함된 노트북](Final_Project.ipynb)

서울 공공자전거 대여 기록 8,760시간을 검증하고 정상 운영 시간의 수요를 추정한다. 가설검정에는 완전 운영일 352일을 사용한다. 마지막 73일은 최종 평가용으로 남겨 두었다. 기상 관측값을 활용하므로 실제 예보 기반 성능과 다를 수 있다.

## 재현 방법

1. Python 3.12 환경에서 이 저장소를 다운로드해 압축을 푼다.
2. 해당 폴더에서 다음 명령을 실행한다.

~~~bash
python -m pip install -r requirements.txt jupyterlab
python -m jupyterlab
~~~

3. Final_Project.ipynb를 열고 커널을 다시 시작한 뒤 전체 셀을 실행한다. 한글 글꼴이 없을 경우 처음 한 번 글꼴을 내려받는다. 원본 CSV가 없으면 UCI에서 자동으로 내려받는다.
4. index.html은 실행한 노트북에서 내보낸 정적 웹 문서다. 브라우저에서 바로 열 수 있으며 시간 선택, 그래프 확대, 코드 접기 기능을 제공한다. 노트북을 수정한 후에는 HTML도 다시 내보내야 한다.

## 데이터 출처

Easwaramoorthy, S. (2020). [Seoul Bike Sharing Demand](https://doi.org/10.24432/C5F62R). UCI Machine Learning Repository. [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). SeoulBikeData.csv는 원본 파일이며 운영 여부 필터링과 파생변수 생성은 노트북에서 진행한다.
