---
title: "그래프는 정상인데 Alert가 울린다: PromQL Alert와 지표 수집 지연, offset"
date: 2026-11-20 22:10:00 +0900
categories: [Case Study, Observability]
tags: [gcp, cloud-monitoring, promql, alerting, observability]
description: "Cloud Monitoring에서 PromQL로 만든 성공률 Alert가, 나중에 본 그래프에서는 임계치를 넘지 않은 구간에서 울린 사례입니다. LB 지표가 최대 210초 늦게 보인다는 점, PromQL 조건이 매 평가 시점의 현재 시각 기준으로 계산된다는 점, offset·duration·evaluation interval로 오탐과 탐지 지연 사이의 균형을 잡는 방법을 정리합니다."
---

> **Scope:** GCP Cloud Monitoring에서 운영하던 서비스 성공률 Alert 하나를 분석하고 조정한 과정을 정리한 글입니다. 쿼리와 설정값은 실제 정책이 아닌 형태 예시입니다. 다른 Alert 전체에 일반화한 결과는 아닙니다.
{: .prompt-info }

## 1. 상황

요청 수로 계산하는 **서비스 성공률 Alert**가 울렸는데, 나중에 같은 구간의 그래프를 보면 성공률이 임계치 아래로 내려간 적이 없었습니다. 장애 대응 측면에서는 "실제 장애인데 그래프가 늦게 그려진 것인지", "Alert가 잘못 울린 것인지"를 구분해야 했습니다.

확인은 두 가지를 맞춰 보는 것부터 시작했습니다.

* Alert가 열린 시각
* 그 시각에 Alert가 평가했을 지표 구간과, 나중에 그래프에서 본 같은 구간의 값

---

## 2. LB 지표는 늦게 보입니다

Cloud Monitoring의 지표 목록에는 지표마다 수집 주기와 보이기까지의 지연이 적혀 있습니다. 예를 들어 Application LB의 요청 수 지표는 다음과 같습니다(`https_lb_rule`은 global external·classic Application LB의 리소스 유형이고, regional external LB는 `http_external_regional_lb_rule`을 씁니다).

| 지표 | 종류 | 수집 주기 | 보이기까지의 지연 |
|---|---|---|---|
| `loadbalancing.googleapis.com/https/request_count` | DELTA, INT64 | 60초마다 샘플링 | 샘플링 후 **최대 210초** 동안 보이지 않을 수 있음 |

요청 수로 계산하는 성공률 Alert라면 이런 지연을 전제로 봐야 합니다. 그래프는 사람이 나중에 열어 보기 때문에 대부분 수집이 끝난 데이터를 그립니다. 반면 Alert는 **방금 전 구간**을 계속 평가합니다.

---

## 3. PromQL 조건은 매번 현재 시각 기준으로 계산됩니다

Cloud Monitoring의 PromQL 조건(`conditionPrometheusQueryLanguage`)은 평가 주기마다 쿼리를 **현재 시각 기준으로 평가**합니다. 예를 들어 5분 범위로 성공률을 계산하면, 평가 시점 직전 5분 중 마지막 몇 분은 아직 들어오지 않은 샘플이 있을 수 있습니다.

```text
시간 →           T-510s          T-300s     T-210s            T (평가 시점)
offset 없음                          [──────── 5m 범위 ────────]
                                                └ 이 구간은 아직 다 안 들어왔을 수 있음
offset 210s       [──────── 5m 범위 ────────]
                                    └ 수집 지연 구간을 대부분 피해서 평가
```

성공률은 성공 요청 수를 전체 요청 수로 나눈 비율입니다. 응답 코드별 시계열이 평가 시점에 서로 다른 정도로 들어와 있다면, 분자와 분모가 다른 완성도로 계산돼 비율이 실제보다 낮게 나올 수 있습니다. 나중에 데이터가 다 들어온 뒤 그래프를 보면 정상 값으로 보이고, 그래서 "그래프는 정상인데 Alert가 울린" 것처럼 보입니다.

> 위 설명은 지표 수집 지연과 PromQL 평가 방식에서 나오는 가능한 설명입니다. 제품 내부에서 데이터가 어떤 순서로 반영되는지까지 확인한 것은 아닙니다.
{: .prompt-warning }

---

## 4. 조정과 검증

### offset으로 평가 구간을 과거로 옮기기

PromQL의 `offset`은 범위 선택의 기준 시점을 과거로 옮깁니다. 이 사례에서는 `offset 210s`를 적용했습니다. 위 LB 요청 지표의 문서상 최대 지연과 같은 값입니다. 다만 문서의 210초는 60초 샘플링이 끝난 뒤부터 세는 지연이라, 평가 구간 끝부분의 샘플은 offset을 두어도 아직 다 들어오지 않았을 수 있습니다. 필요하면 샘플링 간격만큼 여유를 더 둘 수 있고, 그만큼 탐지는 늦어집니다.

아래는 global external Application LB 기준의 형태 예시입니다. 성공의 정의(어떤 응답 코드를 성공으로 볼지)는 서비스마다 다릅니다. 분자에 `or vector(0)`를 둔 것은, 구간 안에 성공 응답이 한 건도 없는 전면 장애 때 분자가 빈 결과가 되어 Alert가 울리지 않는 일을 막기 위해서입니다.

```promql
(
  sum(rate({"loadbalancing.googleapis.com/https/request_count", monitored_resource="https_lb_rule", response_code_class="200"}[5m] offset 210s))
  or vector(0)
)
/
sum(rate({"loadbalancing.googleapis.com/https/request_count", monitored_resource="https_lb_rule"}[5m] offset 210s))
< 0.99
```

위 쿼리는 Cloud Monitoring PromQL의 UTF-8 표기로, 원래 지표 이름을 따옴표로 감싸 중괄호 안에 씁니다. Cloud CDN 문서의 PromQL 예시도 이 지표 계열에 같은 표기와 `rate()`를 씁니다. 기존(legacy) 표기에서는 지표 이름의 첫 `/`를 `:`로, 나머지 특수문자를 `_`로 바꿔 `loadbalancing_googleapis_com:https_request_count{monitored_resource="https_lb_rule"}`처럼 씁니다. 실제 정책에서는 대상 LB나 Backend를 라벨로 좁혀야 합니다.

### duration과 evaluation interval

PromQL 조건에는 평가와 관련된 값이 두 가지 더 있습니다.

| 필드 | 의미 | 기본값 |
|---|---|---|
| `duration` | 쿼리 결과가 이 시간 동안 계속 참이어야 Alert가 열림 (그 전에는 pending) | 0 (한 번만 참이어도 열림) |
| `evaluationInterval` | 쿼리를 평가하는 주기. 30초의 배수 | 30초 |

```json
{
  "displayName": "service-success-rate (test)",
  "combiner": "OR",
  "conditions": [
    {
      "displayName": "success rate below threshold",
      "conditionPrometheusQueryLanguage": {
        "query": "<위 PromQL>",
        "duration": "120s",
        "evaluationInterval": "60s"
      }
    }
  ]
}
```

### 기존 정책 옆에 테스트 Alert를 두고 비교

값을 바로 운영 정책에 넣지 않고, `offset`·`duration`·`evaluationInterval` 조합을 바꾼 **테스트 Alert를 기존 정책과 나란히 배포**해 같은 기간 동안 어떻게 다르게 울리는지 비교했습니다. 각 Alert가 울린 시점마다 나중에 완성된 그래프와 맞춰 보며 다음과 같이 나눴습니다.

* **정상 Alert:** 그래프에서도 같은 구간에 성공률이 임계치 아래로 내려감
* **오탐 가능 Alert:** 평가 시점에는 조건이 참이었지만, 완성된 그래프에서는 임계치를 넘지 않음

---

## 5. 오탐과 탐지 지연의 균형

`offset`과 `duration`은 오탐을 줄이는 대신 탐지를 늦춥니다. 성공률이 떨어지기 시작한 시점부터 Alert가 열릴 때까지의 시간은 대략 다음 값들이 더해진 만큼입니다.

| 요소 | 늦어지는 정도 |
|---|---|
| `offset` | offset만큼 (예: 210초) |
| 범위 선택(`[5m]`) | 비율이 임계치 아래로 내려갈 만큼 범위가 채워지는 시간 |
| `evaluationInterval` | 최대 한 주기 |
| `duration` | duration만큼 |

예를 들어 `offset 210s`, `evaluationInterval 60s`, `duration 120s`라면, 범위가 채워지는 시간을 빼고도 최대 6분 30초 정도가 늦어질 수 있습니다. 이 시간이 서비스가 허용하는 탐지 지연 안에 들어오는지를 함께 봐야 합니다. 오탐을 없애는 데만 맞추면, 실제 장애를 늦게 알게 됩니다.

---

## 6. 결과와 한계

* `offset`을 적용하고 테스트 Alert로 조건별 동작 차이를 확인했습니다.
* 오탐 감소를 숫자로 측정하지는 않았습니다. 이 글의 내용은 **해당 성공률 Alert에 한정된 분석과 조정**이며, 모든 Alert에 같은 값을 적용해야 한다는 뜻은 아닙니다.
* 지표마다 수집 지연이 다르므로, 다른 지표로 만든 Alert는 그 지표의 문서 값을 다시 확인해야 합니다.

---

## 7. 핵심 내용 정리

* 그래프와 Alert가 서로 다른 말을 할 때는 먼저 **지표의 수집 지연**을 확인합니다. Cloud Monitoring 지표 목록에 지표별로 적혀 있습니다.
* Cloud Monitoring의 PromQL 조건은 평가 시점의 현재 시각 기준으로 계산됩니다. 최근 구간이 덜 들어온 상태에서 비율을 계산하면 값이 흔들릴 수 있습니다.
* `offset`은 수집 지연 구간을 대부분 피해서 평가하게 하고, `duration`은 일시적인 값 흔들림을 걸러 냅니다. 둘 다 **탐지 지연과 맞바꾸는 값**입니다.
* 새 조건은 기존 정책 옆에 테스트 Alert로 두고, 완성된 그래프와 비교해 정상 Alert와 오탐 가능 Alert를 나눠 판단합니다.

### 함께 알아 둘 동작

* PromQL 조건으로 열린 Alert는 정책의 자동 종료(autoclose) 설정을 따르지 않습니다. 조건이 마지막으로 참이었던 뒤 **270초와 evaluation interval의 2배 중 큰 시간**이 지나면 닫힙니다.
* Cloud Monitoring의 PromQL은 지표 유형을 엄격히 구분합니다. GAUGE 지표에 `rate()`를 쓰는 것처럼 유형에 맞지 않는 함수는 동작하지 않습니다.

---

## 8. 공식 레퍼런스

* [Google Cloud Docs — Google Cloud metrics (loadbalancing: https/request_count)](https://cloud.google.com/monitoring/api/metrics_gcp_i_o)
* [Google Cloud Docs — Cloud Monitoring API: alertPolicies (PrometheusQueryLanguageCondition)](https://cloud.google.com/monitoring/api/ref_v3/rest/v3/projects.alertPolicies)
* [Google Cloud Docs — Create PromQL-based alerting policies (Console)](https://cloud.google.com/monitoring/promql/create-promql-alerts-console)
* [Google Cloud Docs — Mapping Cloud Monitoring metric names to PromQL](https://cloud.google.com/monitoring/promql/promql-mapping)
* [Google Cloud Docs — Cloud CDN logs and metrics (PromQL examples on load balancing metrics)](https://cloud.google.com/cdn/docs/logging)
* [Google Cloud Docs — Alerting behavior (alignment periods and retest windows)](https://cloud.google.com/monitoring/alerts/concepts-indepth)
* [Prometheus Docs — Querying basics (offset modifier)](https://prometheus.io/docs/prometheus/latest/querying/basics/#offset-modifier)
