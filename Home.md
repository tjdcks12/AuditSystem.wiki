## 자체등급분류시스템 개발

### [1. 개발 환경](https://github.com/tjdcks12/KakaogamesOfficialHomepage/wiki/1.-%EA%B0%9C%EB%B0%9C%ED%99%98%EA%B2%BD)

### [2. 인프라 환경](https://github.com/tjdcks12/KakaogamesOfficialHomepage/wiki/2.-%EC%9D%B8%ED%94%84%EB%9D%BC-%ED%99%98%EA%B2%BD)
2-1. 인프라 다이어그램 <br>
2-2. DB 구성 <br>

### [3. 기능](https://github.com/tjdcks12/KakaogamesOfficialHomepage/wiki/3.-%EA%B8%B0%EB%8A%A5)
3-1. 권한 관리 <br>
3-2. 공지사항 <br>
3-3. 등급분류 신청 <br>
3-4. 내용수정 <br>
3-5. 사후관리 <br>
3-6. 문의<br>
3-7. 개인정보 <br>
3-8. 게임위 API 연동<br>

### [4. 기술](https://github.com/tjdcks12/KakaogamesOfficialHomepage/wiki/4.-%EA%B8%B0%EC%88%A0)
4-1. Thymeleaf <br>
-- 타임리프 레이아웃
-- xss
4-2. Code Table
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

### [5. 이슈](https://github.com/tjdcks12/KakaogamesOfficialHomepage/wiki/5.-%EC%9D%B4%EC%8A%88)
5-1. ELB 붙었을때 스프링시큐리티 세션 유지 문제 (Sticky session OR cookie) <br>
5-2. JPA n+1 <br>
5-3. JPA 순환참조