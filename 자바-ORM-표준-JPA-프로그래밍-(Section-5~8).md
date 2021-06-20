## 05. 연관관계 매핑 기초

### 연관관계가 필요한 이유
   - 객체를 테이블에 맞추어 모델링할 경우, 참조 대신에 외래 키를 그대로 사용해 참조하는 테이블에서 외래 키 식별자를 직접 다루게 된다.   
      이러한 방법은 객체 지향적이지 않다.
   
   - 테이블은 외래 키로 조인을 사용해 연관된 테이블을 찾고, 객체는 참조를 사용해 연관된 객체를 찾는다는 큰 차이점이 있다.
   
   - 이러한 차이점이 존재하기 때문에, 객체를 테이블에 맞추어 데이터 중심적으로 모델링을 할 경우, 협력 관계를 만들 수 없다.
   
   > 객체의 참조와 테이블의 외래 키를 매핑하는 연관관계 매핑을 사용하여 객체 내에서 데이터의 조인관계를 표현하면 객체 지향적인 모델링이 가능하다.


<br>


### 단방향 연관관계

```java
@Entity 
public class Member {
 
   @Id @GenerateValue
   private Long id;   
   
   @Column(name = "USERNAME")  
   private String name;  
   private int age; 
   
   @ManyToOne 
   @JoinColumn(name = "TEAM_ID") 
   private Team team; 
}
```
- 객체의 참조와 테이블의 외래키를 매핑

```java
//팀 저장 
Team team = new Team(); 
team.setName("TeamA");  em.persist(team); 
 
//회원 저장 
Member member = new Member();  member.setName("member1"); 
member.setTeam(team); //단방향 연관관계 설정, 참조 저장  
em.persist(member); 

//조회 
Member findMember = em.find(Member.class, member.getId());

//참조를 사용해서 연관관계 조회 
Team findTeam = findMember.getTeam();

// 새로운 팀B 
Team teamB = new Team(); 
teamB.setName("TeamB");  
em.persist(teamB); 
 
// 회원1에 새로운 팀B 설정  
member.setTeam(teamB); 
```

<br>


### 양방향 연관관계와 연관관계의 주인
```java
@Entity 
public class Member {
 
   // Member Entity는 단방향과 동일하게 설정해줌.
   @Id @GenerateValue
   private Long id;   
   
   @Column(name = "USERNAME")  
   private String name;  
   private int age; 
   
   @ManyToOne 
   @JoinColumn(name = "TEAM_ID") 
   private Team team; 
}

@Entity 
public class Team {
 
   @Id @GenerateValue
   private Long id;   
   
   private String name;  
   
   // Team Entity는 컬렉션(ArrayList)로 추가함.
   @OneToMany(mappedBy = "team") 
   List<Member> members = new ArrayList<Member>();
}

```

<br>


### 객체와 테이블이 관계를 맺는 것의 차이
1. 객체 연관관계 : 2개
- 회원 -> 팀 연관관계 1개 / 팀 -> 회원 연관관계 1개
- 단방향 관계 2개로 구성되어야 양방향 참조 가능 (결국 객체의 양방향 관계는 서로 다른 단방향 관계 2개로 구성되어 있다는 의미)

2. 테이블 연관관계 : 1개
- 회원 <-> 팀의 연관관계 1개
- 테이블은 외래 키 하나로 두 테이블의 양방향 연관관계 관리 가능

<br>

### 연관관계의 주인 (Owner)
- 양방향 매핑 시 객체의 두 관계중 하나를 연관관계의 주인으로 지정한다.
- 연관관계의 주인만이 외래 키를 관리할 수 있다 (외래키의 등록 및 수정 가능)
- 주인이 아닌 객체는 읽기만 가능하다
- 주인이 아닐 경우 mappedBy 속성으로 주인을 지정해주어야 한다. (주인 객체는 mappedBy 속성 사용 불가)
- 연관관계의 주인은 외래 키를 가지고 있는 객체이다.
- 순수 객체 상태를 고려해 항상 양쪽에 값을 설정해주어야 하며, 이 때 무한 루프를 조심해야 한다.