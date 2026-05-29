# STOCKIT Backend Wiki

STOCKIT Backend Wiki는 프로젝트의 주요 설계 의도, 시스템 구조, 데이터 모델, 개발 규칙, 테스트, 배포 전략을 정리하는 문서 공간입니다. README가 프로젝트 소개와 실행 진입점을 담당한다면, Wiki는 프로젝트를 이해하고 유지보수하기 위한 상세 문서를 담당합니다.

## Wiki 목차

| 번호 | 페이지 | 내용 |
| :--- | :--- | :--- |
| 1 | [프로젝트 개요](1.-프로젝트-개요) | 프로젝트 목적, 문제 정의, 사용자 역할, 전체 서비스 흐름을 정리합니다. |
| 2 | [시스템 아키텍처](2.-시스템-아키텍처) | Frontend, Backend, DB, Elasticsearch, CI/CD, Kubernetes 구성과 요청 흐름을 정리합니다. |
| 3 | [ERD](3.-ERD) | 주요 테이블 관계, 도메인별 데이터 구조, 핵심 상태값을 정리합니다. |
| 4 | [코딩 컨벤션](4.-코딩-컨벤션) | 패키지 구조, 계층별 책임, API 응답 형식, 예외 처리, 네이밍 규칙을 정리합니다. |
| 5 | [기능 테스트](5.-기능-테스트) | 주요 기능별 테스트 시나리오, API 검증 결과, 회귀 테스트 체크리스트를 정리합니다. |
| 6 | [무중단 배포](6.-무중단-배포) | Jenkins, Docker, Kubernetes 기반 Blue-Green 배포 전략과 롤백 절차를 정리합니다. |
| 7 | [Elasticsearch 도입](7.-Elasticsearch-도입) | 순환재고 거래처 검색/추천 성능 개선을 위해 Elasticsearch를 도입한 배경, 구조, 테스트 결과를 정리합니다. |
| 8 | [Spring Batch 도입](8.-Spring-Batch-도입) | 매장 발주 자동 승인 배치를 `@Scheduled` for-loop 에서 Spring Batch 로 단계별 전환한 과정과 성능 측정 계획을 정리합니다. |
| 9 | [Spring Security](9.-Spring-Security) | JWT Stateless 인증, URL 패턴 RBAC, Refresh Token 관리 및 본사 승인 워크플로우를 정리합니다. |

## 1. 프로젝트 개요

이 페이지에서는 STOCKIT이 해결하려는 문제와 서비스의 전체 맥락을 설명합니다.

- 프로젝트 목표
- 서비스 대상 사용자
- 본사, 매장, 물류창고 역할 구분
- 전체 업무 흐름
- 주요 도메인 요약

## 2. 시스템 아키텍처

이 페이지에서는 서비스가 어떤 인프라와 컴포넌트로 구성되는지 정리합니다.

- 전체 시스템 구성도
- 요청 라우팅 구조
- Backend 내부 계층 구조
- DB, Elasticsearch, OpenAI 연동 구조
- Actuator/Prometheus 모니터링 구조
- 운영 환경 구성

## 3. ERD

이 페이지에서는 핵심 도메인의 데이터 모델을 정리합니다.

- 사용자/권한 테이블
- 상품/카테고리/거래처 테이블
- 인프라/매장/창고 매핑 테이블
- 매장 발주/입고/판매 테이블
- 본사 발주 테이블
- 창고 입출고 테이블
- 순환재고/ESG 관련 테이블

## 4. 코딩 컨벤션

이 페이지에서는 팀이 동일한 방식으로 백엔드 코드를 작성하기 위한 규칙을 정리합니다.

- 패키지 구조
- Controller 작성 규칙
- Service 작성 규칙
- Repository 작성 규칙
- DTO 작성 규칙
- 공통 응답 형식
- 예외 처리 방식
- 인증/인가 처리 기준
- 트랜잭션 적용 기준

## 5. 기능 테스트

이 페이지에서는 구현된 기능이 정상 동작하는지 검증한 내용을 정리합니다.

- 테스트 대상 기능
- 테스트 계정/권한
- API 테스트 시나리오
- 정상 케이스
- 실패 케이스
- 회귀 테스트 체크리스트
- Postman 또는 Swagger 검증 결과

## 6. 무중단 배포

이 페이지에서는 운영 환경 배포 전략과 장애 대응 방식을 정리합니다.

- Jenkins Pipeline 흐름
- Docker 이미지 빌드 방식
- Kubernetes 배포 구조
- Blue-Green 배포 전략
- readiness/liveness 헬스체크
- Service selector 전환 방식
- 배포 실패 시 롤백 절차
- 운영 체크리스트

## 7. Elasticsearch 도입

이 페이지에서는 순환재고 거래처 검색과 추천 기능의 성능 문제를 해결하기 위해 Elasticsearch를 도입한 과정을 정리합니다.

- AS-IS 구조와 병목
- Elasticsearch 도입 목표
- 목록 검색 전환 구조
- kNN 기반 추천 후보 검색 구조
- RDB와 Elasticsearch 동기화 방식
- 장애 시 fallback 전략
- AS-IS/TO-BE 부하 테스트 결과

## 8. Spring Batch 도입

이 페이지에서는 매장 발주 자동 승인 배치를 `@Scheduled` + for-loop 구조에서 Spring Batch 로 단계별 전환한 과정을 정리합니다.

- 배경 및 도입 목적
- AS-IS 구조와 문제점
- 단계별 전환 전략 개요
- Stage 1 — Spring Batch 기본 도입 + 중복 방지
- Stage 2 — Chunk 전환 + JobParameter (현재)
- Stage 3 — Partitioned Step 병렬 처리 (예정)
- Stage 4 — faultTolerant retry/skip (예정)
- Stage 5 — MSA 분리 (예정)
- 단계별 성능 측정 계획
- 예상 이슈 및 해결 방법

## 9. Spring Security

이 페이지에서는 본사/매장/물류창고 3개 권한군의 인증·인가 체계를 정리합니다.

- Spring Security 도입 배경
- JWT Stateless 인증
- URL 패턴 RBAC
- Refresh Token 관리 + 본사 승인 워크플로우
