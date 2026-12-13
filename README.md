# 김준혁 | Backend Developer

Java와 Spring Boot로 모임·일정·루틴 관리 API를 개발합니다.

[Portfolio](https://junhyuk-dev.vercel.app/) · [Email](mailto:kjh27256901@gmail.com)

## 프로젝트

### <img src="https://raw.githubusercontent.com/ddo0122/ddo0122/main/assets/moeasy.png" width="28" alt="" /> MoEASY

모임 탐색·일정 조율·출석·정산을 지원하는 플랫폼의 백엔드 2인 개발에 참여했습니다.
초기 구성·DB 스키마·S3 연동, 모임 관리·추천, 일정·가용시간 투표, 출석·티어를 담당했습니다.

- **일정 조율:** 가용시간 교집합 계산, 추천 토큰 검증, 일정 확정 요청의 멱등성 처리
- **실시간 알림:** 커밋 후 Redis Pub/Sub·WebSocket 변경 알림과 REST 재동기화
- **추천·출석:** HMAC 커서 기반 추천 피드, 종료 명단 보존과 활동 기반 티어 배치

[Repository](https://github.com/DMU-MoEASY/MoEASY-BE) · [작성한 PR](https://github.com/DMU-MoEASY/MoEASY-BE/pulls?q=is%3Apr+is%3Amerged+author%3Addo0122) · [구현 상세](https://junhyuk-dev.vercel.app/projects/moeasy/)

### <img src="https://raw.githubusercontent.com/ddo0122/ddo0122/main/assets/lirouti.png" width="28" alt="" /> Lirouti

개인·그룹 루틴 관리 애플리케이션에서 그룹과 그룹 루틴 도메인의 백엔드를 담당했습니다.

- **그룹·루틴:** 생성·초대·가입·방장 권한 검증, 루틴 CRUD와 당일 할당 구현
- **동시성·이력:** MySQL 비관적 잠금, 트랜잭션과 Soft Delete로 삭제·할당 경합 및 이력 보존 처리
- **조회·인증:** QueryDSL Constructor Projection 단일 조회, 재인증 마커와 커서 기반 미조회 목록 구현

[Repository](https://github.com/lirouti/Li-routi_Backend) · [작성한 PR](https://github.com/lirouti/Li-routi_Backend/pulls?q=is%3Apr+is%3Amerged+author%3Addo0122) · [구현 상세](https://junhyuk-dev.vercel.app/projects/lirouti/)

### GLIFE

스마트 글러브·AI 산업안전교육 플랫폼에서 **Unity Leap Motion 연동과 소화기 분사 VFX**를 담당했습니다.
2025 동양미래EXPO 우수상 수상 및 KES 2025 전시에 참여했습니다.

[Repository](https://github.com/el-dmu/Expo2025-Unity) · [담당 역할](https://github.com/el-dmu/Expo2025-Unity#팀-정보) · [구현 상세](https://junhyuk-dev.vercel.app/projects/glife/)

## 기술 사용 내역

| 기술 | 적용 프로젝트와 용도 |
| --- | --- |
| Java · Spring Boot | MoEASY·Lirouti의 REST API와 비즈니스 로직 |
| JPA · MySQL · QueryDSL | 도메인 모델링, 비관적 잠금, 트랜잭션, Projection 조회 |
| Redis · WebSocket | MoEASY 투표 변경 알림과 실시간 갱신 |
| AWS S3 · SDK v2 | MoEASY Private Bucket의 Presigned PUT/GET과 객체 삭제 |
| Flyway · JUnit · Mockito · MockMvc | 스키마 마이그레이션, API·경합·롤백 검증 |
| Unity · C# · Leap Motion | GLIFE 손 추적 연동과 소화기 분사 VFX |

## 스터디

- [Tiggle](https://github.com/tiggle-project/tiggle-backend/tree/main/junhyeok): 티켓 예매 백엔드 구현·동시성 제어 비교 스터디, 개인 영역 초기 구성 단계
- [OS-Study](https://github.com/ddo0122/OS-Study): 운영체제 학습 기록
- [Java](https://github.com/ddo0122/java): 자바 학습·실습 코드
