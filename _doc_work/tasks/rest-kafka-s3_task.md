---
name: rest-kafka-s3_task
description: REST → Kafka → S3 구현 작업 목록
date: 2026-12-04
---

# Task: REST → Kafka → S3

Plan: `_doc_work/plan/rest-kafka-s3_plan.md` · Issue: #1

## P1 인프라
- [ ] T1. `docker-compose.yml` 작성: kafka(KRaft, apache/kafka), connect, minio, minio-init(mc로 `events-raw` 버킷 생성)
- [ ] T2. `connect/Dockerfile` 작성: cp-kafka-connect 기반, S3 Sink 커넥터 버전 고정 설치
- [ ] T3. 토픽 `events`(파티션 3)와 `events.dlq` 생성을 초기화 단계에 넣기
- [ ] T4. 헬스체크 추가와 `depends_on` 조건 설정

## P2 ingest-api
- [ ] T5. `ingest-api/` Gradle 프로젝트 생성 (Spring Boot 3, Java 21, web, validation, kafka, actuator)
- [ ] T6. `EventRequest` DTO 작성 (Bean Validation)과 기본값 채우기 (eventId, occurredAt)
- [ ] T7. `EventController` 작성: `POST /events`에서 단건과 배열 모두 처리, 202/400/503 응답
- [ ] T8. `EventPublisher` 작성: KafkaTemplate으로 key=eventId 전송, `acks=all`, idempotence 설정, 동기 확인
- [ ] T9. 테스트 작성: 컨트롤러 슬라이스 테스트, EmbeddedKafka 또는 Testcontainers로 퍼블리셔 테스트
- [ ] T10. `ingest-api/Dockerfile` 작성 (멀티스테이지)과 compose에 서비스 추가

## P3 커넥터
- [ ] T11. `connect/s3-sink.json` 작성: MinIO endpoint, path-style, JsonFormat, TimeBasedPartitioner, DLQ
- [ ] T12. `scripts/register-connector.sh` 작성 (멱등 PUT `/connectors/s3-sink/config`)

## P4 E2E
- [ ] T13. `scripts/e2e.sh` 작성: N건 POST → 폴링 → `mc cat`으로 줄 수 비교 → 성공하면 exit 0, 실패하면 1

## P5 문서
- [ ] T14. README에 아키텍처 요약과 실행 방법 추가
- [ ] T15. Report 작성: `_doc_work/report/rest-kafka-s3_issue1_report.md`
