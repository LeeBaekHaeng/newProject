---
name: rest-kafka-s3
description: REST로 받은 이벤트를 Kafka를 거쳐 S3에 적재하는 파이프라인의 아키텍처와 설계 결정
date: 2026-12-04
---

# REST → Kafka → S3 아키텍처

## 1. 구성도

```
[Client] --HTTP POST /events--> [ingest-api (Spring Boot)]
                                        │ produce (key=eventId)
                                        ▼
                                 [Kafka topic: events]
                                        │ consume
                                        ▼
                         [Kafka Connect + S3 Sink Connector]
                                        │ PUT object
                                        ▼
                 [S3 / MinIO]  s3://events-raw/topics/events/yyyy/MM/dd/HH/*.json
```

## 2. 설계 결정 (ADR 요약)

| # | 결정 | 대안 | 선택 이유 |
|---|---|---|---|
| D1 | Spring Boot 3 / Java 21 | FastAPI, Node | spring-kafka가 성숙하고, 검증·관측 기능(Actuator)을 기본으로 제공 |
| D2 | Kafka → S3는 Confluent S3 Sink Connector | 직접 만든 컨슈머 | 오프셋·배치·재시도·exactly-once 파일 쓰기를 커넥터가 처리하므로 구현할 코드가 줄어듦 |
| D3 | 포맷은 JSON Lines | Avro, Parquet | 초기 단계에서 스키마 레지스트리 없이 바로 쓸 수 있음. 나중에 Parquet로 바꿀 수 있음 (§5) |
| D4 | 파티셔닝은 TimeBasedPartitioner, `yyyy/MM/dd/HH` | 필드 기반 | 시간 범위 조회와 Athena 파티션 프로젝션에 유리 |
| D5 | 로컬 환경은 docker-compose (Kafka KRaft, Connect, MinIO) | 실제 AWS | 비용이 없고 재현 가능. S3 API 호환이라 설정만 바꾸면 전환 가능 |

## 3. 데이터 계약

요청 `POST /events` (`Content-Type: application/json`). 단건 객체 또는 배열을 받는다.

```json
{
  "eventId": "uuid (생략하면 서버가 생성)",
  "type": "string (필수)",
  "occurredAt": "ISO-8601 (생략하면 수신 시각)",
  "payload": { }
}
```

응답:
- `202 Accepted`: `{ "accepted": N, "eventIds": [...] }`
- 검증 실패는 `400`, Kafka 전송 실패는 `503`

Kafka 메시지:
- key: `eventId`
- value: 검증을 거친 JSON 이벤트에 `receivedAt` 필드를 추가한 것

## 4. 판정 기준 (신뢰성·품질)

- **Producer**: `acks=all`, `enable.idempotence=true`. `202`는 전송 결과를 확인한 뒤에 응답한다(동기 확인).
- **토픽**: `events`, 파티션 3개. 로컬은 replication 1, 운영은 3.
- **Sink**: `flush.size=1000` 또는 `rotate.interval.ms=60000` 중 먼저 도달하는 조건으로 파일을 닫는다.
- **실패 메시지**: 변환에 실패한 메시지는 DLQ 토픽 `events.dlq`로 보낸다(`errors.tolerance=all`).
- **완료 판정**: API로 보낸 N건이 S3 객체에 정확히 N줄로 존재해야 한다. E2E 테스트로 검증한다.

## 5. 향후 확장 (범위 밖)

- Schema Registry와 Avro/Parquet 도입
- AWS MSK와 실제 S3, IAM Role 기반 인증
- 인증(API Key/JWT)과 rate limit
