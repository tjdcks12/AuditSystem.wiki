## 자체등급분류시스템 개발

카카오게임즈의 자체등급분류 사업자 지위를 유지하기 위한 시스템으로, BTB구조의 웹어플리케이션. <br><br>
주요 기능은 게임물의 등급심사를 진행하기위한 각 권한 설계 및 회사별 유저 관리, 등급 분류 신청서 폼 제공, 게임물 수정신고 및 게임물 사후관리 기능 제공이 있으며 <br><br>
게임물 관리 위원회(https://www.grac.or.kr)와 협의하여 API 연계가 이루어지고, 게임위측간에 데이터 제공 API 서버 역할을 포함한다.

### [1. 개발 환경](https://github.com/tjdcks12/kakaogamesAuditSystem/wiki/1.-%EA%B0%9C%EB%B0%9C%ED%99%98%EA%B2%BD)

### [2. 인프라 환경](https://github.com/tjdcks12/kakaogamesAuditSystem/wiki/2.-%EC%9D%B8%ED%94%84%EB%9D%BC-%ED%99%98%EA%B2%BD)
2-1. 인프라 다이어그램 <br>
2-2. DB 구성 <br>

### [3. 기능](https://github.com/tjdcks12/kakaogamesAuditSystem/wiki/3.-%EA%B8%B0%EB%8A%A5)
3-1. 권한 관리 <br>
3-2. 공지사항 <br>
3-3. 등급분류 신청 <br>
3-4. 내용수정 <br>
3-5. 사후관리 <br>
3-6. 문의<br>
3-7. 개인정보 <br>
3-8. 게임위 API 연동<br>

### [4. 기술](https://github.com/tjdcks12/kakaogamesAuditSystem/wiki/4.-%EA%B8%B0%EC%88%A0)
4-1. Thymeleaf <br>
-- 타임리프 레이아웃 <br>
-- xss <br>
4-2. Code Table <br>
4-2. Spring Security <br>
4-3. AOP <br>
4-4. JPA <br>
-- 외래키 관계설정 (실제 외래키 잡지않고 설정)
4-5. JPA Criteria<br>
4-6. EhCache <br>
4-7. Logback <br>
4-8. Pagination <br>
4-9. 파일시스템 심볼릭링크? (동기화되는것) <br>
4-10. OAuth 2.0 <br>

### [5. 이슈](https://github.com/tjdcks12/kakaogamesAuditSystem/wiki/5.-%EC%9D%B4%EC%8A%88)
5-1. ELB 붙었을때 스프링시큐리티 세션 유지 문제 (Sticky session OR cookie) <br>
5-2. JPA n+1 <br>
5-3. JPA 순환참조