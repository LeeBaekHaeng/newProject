---
name: rest-kafka-s3_plan
description: REST → Kafka → S3 파이프라인 구현 계획
date: 2026-12-04
issue: "https://github.com/LeeBaekHaeng/newProject/issues/1"
arch: _doc_arch/rest-kafka-s3.md
---

# Plan: REST → Kafka → S3 구현

## 목표

HTTP로 받은 이벤트가 Kafka를 거쳐 S3(로컬에서는 MinIO)에 JSON Lines로 시간별 파티션에 적재되게 한다. 이 흐름을 로컬 docker-compose 한 번으로 재현할 수 있어야 한다.

## 범위

- 포함: ingest-api, docker-compose 인프라, S3 Sink 커넥터 설정, E2E 검증 스크립트
- 제외: 운영 AWS 배포, 인증, 스키마 레지스트리 (arch §5 참고)

## 단계

| 단계 | 내용 | 완료 기준 |
|---|---|---|
| P1 인프라 | docker-compose로 Kafka(KRaft), Kafka Connect(S3 Sink 플러그인 포함), MinIO, 버킷 초기화 구성 | `docker compose up` 후 Connect REST `/connector-plugins`에 S3SinkConnector가 보임 |
| P2 ingest-api | Spring Boot 앱 작성: `POST /events`, 검증, KafkaTemplate 동기 전송 | 단위·슬라이스 테스트 통과, `202` 응답 |
| P3 커넥터 | `connect/s3-sink.json` 작성과 등록 스크립트 | 커넥터 상태 RUNNING |
| P4 E2E | N건을 POST한 뒤 MinIO 객체의 줄 수를 세어 N과 같은지 검증하는 스크립트 | 스크립트 exit 0 |
| P5 문서 | README 실행 방법, Report 작성 | `_doc_work/report/rest-kafka-s3_issue1_report.md` |

## 리스크

| 리스크 | 대응 |
|---|---|
| 로컬에 Java가 설치되어 있지 않음 | 빌드는 Docker 멀티스테이지(Gradle 이미지)로 처리하고, 호스트 JDK가 없어도 되게 한다 |
| S3 Sink 플러그인 설치(라이선스, 다운로드) | Connect 이미지 빌드 시 `confluent-hub install`로 설치하고 버전을 고정한다 |
| 파일 flush 지연 때문에 E2E가 불안정함 | E2E에서는 `rotate.interval.ms`를 짧게 쓰는 프로필을 두고 폴링으로 대기한다 |
