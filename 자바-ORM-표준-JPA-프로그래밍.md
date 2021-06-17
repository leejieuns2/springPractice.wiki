## 01. JPA 소개

  ### 1. ORM (Object-Relational Mapping)
  - 객체 관계 매핑
  - 객체는 객체대로 설계, 관계형 DB는 관계형 DB에 맞게 설계 진행
  - ORM 프레임워크가 중간에서 객체와 관계형 DB를 매핑해준다.
  - 대중적인 언어에는 대부분 ORM 기술이 존재할 정도로 매우 중요하다.


## 02. JPA 시작
  ### 1. JPA 구동 방식
  1) Persistence -> META-INF/persistence.xml 을 통해 설정 정보 조회
  2) EntityManagerFactory 생성
  3) EntityManagerFactory를 이용해 EntityManager 생성
  4) `@Entity` Annotation 과 `@Id` Annotataion을 정의해 JPA가 관리할 객체와 객체의 PK 매핑해줌.

  ### 주의사항   
  - EntityManagerFactory는 하나만 새성해서 애플리케이션 전체에서 공유됨.   
  - EntityManager는 Thread간의 공유가 불가능하기 때문에 사용 후 close 해주어야 함.   
  - JPA의 모든 데이터 변경은 트랜잭션 안에서 실행되기 때문에 CRUD 실행 전 트랜잭션 생성해주어야 함.   

  ```java
      EntityTransaction tx = entityManager.getTransaction();
      tx.begin();
      
      try {
        // write code
        tx.commit();
      } catch (Exception e) {
        tx.rollback();
      } finally {
        entityManager.close();
      }
  ```

2. JPQL
- JPA는 SQL을 추상화한 JPQL이라는 객체 지향 쿼리 언어를 제공한다.
- SQL과 문법이 유사하며, SELECT, FROM, WHERE, GROUP BY, HAVING, JOIN을 지원한다.
- JPQL은 테이블이 아닌 객체를 대상으로 검색하는 객체 지향 SQL로, 엔티티 객체를 대상으로 쿼리한다
- 특정 데이터베이스 SQL에 의존하지 않는다는 특징이 있다.

