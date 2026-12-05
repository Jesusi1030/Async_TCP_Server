# Async-TCP-Game-Server

## 프로젝트 개요

2025년 2학기 대학 재학 중 Rookiss 게임 서버 프로그래밍 강의를 기반으로 진행한 비동기식 TCP 멀티플레이 서버 학습 프로젝트입니다.

## 기술 스택

- C#
- .NET Core 3.1
- Unity
- TCP/IP
- SocketAsyncEventArgs
- XML

## 주요 학습 및 구현 내용

- 비동기 소켓 기반 클라이언트 연결 및 송수신
- Session 기반 연결 관리
- RecvBuffer 및 SendBuffer를 활용한 데이터 처리
- TCP 패킷 분할 및 병합 처리
- JobQueue 기반 동시성 제어
- PriorityQueue 및 JobTimer 기반 작업 스케줄링
- XML 기반 패킷 클래스 자동 생성
- DummyClient 및 Unity 클라이언트 연동 테스트

## 개발 결과

서버의 주요 구성 요소와 데이터 처리 흐름을 분석하고, 구현 과정과 테스트 결과를 최종보고서로 정리하였습니다.

## 한계 및 개선 방향

- 단일 GameRoom 구조
- 패킷 유효성 검사 보완 필요
- 서버 성능에 대한 정량적 측정 부족
- 멀티룸 구조 및 모니터링 기능 추가 필요

## 프로젝트 자료

- 서버 개발 최종보고서: Docs 폴더 참고

## 참고 자료

Rookiss 게임 서버 프로그래밍 강의

본 프로젝트는 강의를 기반으로 구현한 학습용 프로젝트이며, 독자적으로 설계한 상용 서버가 아닙니다.
