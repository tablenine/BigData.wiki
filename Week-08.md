8-2 Statistic for Big Data I

- Background : 통계적 추론
  - 표본 데이터로부터 모집단에 대한 결론을 도출하는 방법
- Two Key method
  - Hypothesis Tests (sighificance tests)
    - H<sub>0</sub> : Null hypothesis(영가설)
      - 실험그룹이 서로 차이가 없음

    - H<sub>a</sub> : Alternative hypothesis(대립가설)
      - 실험그룹이 차이가 있음

    - 예

      - 새 광고를 한 후 광고 전과 광고 후의 판매율을 비교

      - 제약회사 신약의 효과를 보기위해 가짜약과 신약을 투여해 비교

    |                        |     Do not reject H<sub>0</sub>      |    Reject H<sub>0</sub>     |
    | :--------------------: | :----------------------------------: | :-------------------------: |
    | H<sub>0</sub> is true  |        Correct Decision 1 - a        | Type 1 error a (실제로 같지만 다름) |
    | H<sub>0</sub> is false | Type 2 error b (실제로는 차이가 있지만 차이가 없음) |   Correct Decision 1 - b    |

    + p-value : 실제 차이가 없지만 우연에 의해서 다른 결과가 나올 확률
      + 100번의 실험 중 90번의 같은결과와 10번으 다른 결과가 나오면 p-value = 0.1

  -  Confidence intervals