# 3장 템플릿

## 예외처리 기능을 갖춘 DAO

서버에서는 제한된 개수의 DB 커넥션을 만들어서 **재사용 가능한 풀로 관리한다.**<br>
명시적으로 `close()`해서 돌려줘야지만 다시 풀에 넣었다가 다음 커넥션 요청이 있을 때 사용할 수 있다.

```java
public void deleteAll() throws SQLException {
	Connection c = dataSoucre.getConnection();

	// 여기서 오류나면 close()까지 도달하지 못하고 멈춘다.
	PreparedStatement ps = c.preparedStatement("delete from users");
	ps.executeUpdate();

	ps.close();
	c.close();
}
```

그러나 현재 코드에는 예외처리가 없어 중간에 오류가 발생하면 close()에 도달하지 못한다.<br>
계속 오류가 날 때마다 커넥션이 쌓여 풀에 여유가 없어지고, 심각한 경우 서버가 중단될 것이다.

→ **try/catch/finally 구문을 적용하자!**

```java
  public void deleteAll() throws SQLException {
    Connection c = null;
    PreparedStatement ps = null;

    try {
      c = dataSoucre.getConnection();
      ps = c.preparedStatement("delete from users");
      ps.executeUpdate();

    } catch (SQLException e) {
      throw e;

    } finally {
      if (ps != null) {
        try {
          ps.close();
        } catch (SQLException e) {
        }
      }

      if (c != null) {
        try {
          c.close();
        } catch (SQLException e) {
        }
      }
    }
  }
```

## try/catch/finally 코드의 문제점

모든 메서드마다 반복되고 있다. → 우선 변하지 않는 부분을 분석하자.

### 전략 패턴

오브젝트를 아예 둘로 분리하고, **클래스 레벨에서는 인터페이스를 통해서만 의존하도록 만드는 것**

### DI 적용을 위한 클라이언트/컨텍스트 분리

전략 패턴에 따르면 Context가 어떤 전략을 사용하게 할 것인가는 앞단의 Client가 결정하는 게 일반적이다.<br>
**Client가 구체적인 전략의 하나를 선택하여 오브젝트로 만들고 Context에 전달하는 것이다.**

![image.png](image.png)

**여기서 전략은 PreparedStatement를 만들어 줄 Strategy, 구체적인 전략은 인터페이스를 구현한 실제 클래스이다.**

### 마이크로 DI

DI의 가장 중요한 개념은 **제3자의 도움을 통해 두 오브젝트 사이의 유연한 관계**가 설정되도록 만드는 것이다.

일반적으로 DI는 4개의 오브젝트 사이에서 일어난다.

- 의존관계에 있는 두 개의 오브젝트
- 이 관계를 다이나믹하게 설정해주는 오브젝트 팩토리(DI 컨테이너)
- 이를 사용하는 클라이언트

하지만 가끔 **원시적인 전략 패턴 구조를 따른다면**

- 클라이언트가 오브젝트 팩토리의 책임을 함께 지고 있음
- 클라이언트와 전략이 결합됨
- 클라이언트와 DI 관계에 있는 두 개의 오브젝트가 하나의 클래스 안에 담길 수 있음

이런 경우가 있다. DI가 아닌 것 같지만, 자세히 보면 DI가 이루어지고 있다.

**→ DI 장점을 단순화해서 IoC 컨테이너의 도움 없이 코드 내에 적용한 경우를 마이크로 DI라고 한다. (또는 수동 DI)**

> 스프링이 주는 기능 말고 코드의 결합도만 낮추고 싶다면 이런 방식을 쓴다고 함.

---

## JDBC 전략 패턴의 최적화

### 로컬 클래스

UserDao 클래스 안에 내부 클래스로 정의한다.

```java
public void add(User use) throws SQLException {
	class AddStatement implements StatementStrategy {
		User user;
		...
	}
}
```

→ 이렇게 AddStatement가 사용될 곳이 add() 메서드 뿐이라면, 바로 정의해서 쓰는 것도 좋다.

### 익명 내부 클래스

클래스 이름 조차 없앨 수 있다.

```java
jdbcContextWithStatementStrategy(
	new StatementStrategy() {
		public PreparedStatement makePreparedStatement(Connection c)
		throws SQLException { ... }
	}
)
```

> **자바 8부터 도입된 람다식**
>
> ```java
> jdbcContextWithStatementStrategy(c -> c.prepareStatement(...));
> ```

---

## 컨텍스트와 DI

JDBC의 일반적인 작업 흐름을 담당하는 `jdbcContextWithStatementStrategy()` 는 다른 DAO에서도 사용이 가능하므로, UserDao 클래스 밖으로 독립시켜서 모든 DAO가 사용할 수 있도록 하보자.

> 이렇게 하면 JDBC의 예외처리나 반환 처리를 Client(DAO)에서 안봐도 된다.
> Client(DAO)는 오직 실행할 SQL(전략)을 편리하게 전달하는 데에만 집중할 수 있다.

```java
public class JdbcContext {
	private DataSource dataSource;

	public void setDataSource(DataSource dataSource) {
		this.dataSource = dataSource;
	}

	public void workWithStatementStrategy(StatementStrategy stmt) ...
}
```

이렇게 만들면 UserDao에 JdbcContext를 DI 받아서 사용할 수 있다.

```java
public class UserDao {
	private JdbcContext jdbcContext;

	public void setJdbcContext(JdbcContext jdbcContext) {
		this.jdbcContext = jdbcContext;
	}

  public void add(User user) throws SQLException {
    this.jdbcContext.workWithStatementStrategy(c -> {
        PreparedStatement ps = c.prepareStatement(
          "insert into users(id, name, password) values(?,?,?)"
        );

        ps.setString(1, user.getId());
        ps.setString(2, user.getName());
        ps.setString(3, user.getPassword());

        return ps;
      }
    );
  }
}
```

### 빈 의존관계 변경

스프링의 DI는 기본적으로 인터페이스를 사이에 두고 의존 클래스를 바꿔서 사용하도록 하는 게 목적이다.

→ JdbcContext는 구체 클래스이다. JDBC 컨텍스트를 제공해주는 서비스 오브젝트로서 의미가 있을 뿐이라 구현 방법이 바뀔 가능성이 없다. 따라서 인터페이스로 구현하지 않았다.

![image.png](image%201.png)

### 스프링 DI

인터페이스를 사용해서 클래스를 자유롭게 변경할 수 있게 하지 않았지만, 왜 JdbcContext를 UserDao와 DI 구조로 만들어야 하는가?

1. JdbcContext는 스프링 컨테이너의 싱글톤 레지스트리에서 관리되는 싱글톤 빈이다.
2. JdbcContext가 DI를 통해 다른 빈에 의존하고 있기 때문이다.

아까 JdbcContext는 DataSource를 주입받고 있었다. **DI를 위해서는 주입되는 오브젝트와 주입받는 오브젝트 양쪽 모두 스프링 빈으로 등록돼야 한다.**

> 근데 여기서 JDBC 방식 대신 JPA, 하이버나이트 같은 ORM을 사용하면 JdbcContext를 통째로 바뀌어야 한다는데, 그럼 처음부터 인터페이스를 만드는게 낫지 않나?

원칙적으로 인터페이스를 만드는게 맞으나, **기술이 바뀌면 어차피 전략도 전부 바뀌어야 한다.**
→ JDBC가 아니라 JPA를 쓰면? PreparedStatement가 아닌 EntityManager라는 다른 객체를 사용하기 때문에 Context, Client 통째로 내용이 바뀐다. 즉 인터페이스가 의미가 없어짐

>

---

## 템플릿과 콜백

템플릿/콜백 → 전략 패턴의 기본 구조에 익명 내부 클라스를 활용한 방식

**전략 패턴의 컨텍스트를 템플릿**, **익명 내부 클래스로 만들어지는 오브젝트를 콜백**이라고 부른다.

> **템플릿**<br>
> 어떤 목적을 위해 미리 만들어둔 모양이 있는 툴이다.
> ex) JSP는 HTML이라는 고정된 부분에 EL과 스크립릿이라는 변하는 부분을 넣은 일종의 템플릿 파일이다.
>
> **콜백**<br>
> 실행되는 것을 목적으로 다른 오브젝트의 메서드에 전달되는 오브젝트를 말한다.
> 자바에서는 메서드 자체를 파라미터로 전달할 방법이 없기 때문에 메서드가 담긴 오브젝트를 전달해야 한다. functional object라고도 불린다.
> → 말이 좀 어려운데, 특정 조건이 되거나 다른 객체가 작업을 하다가 제 타이밍이 되면 그때 다시 자신을 불러서 실행하라고 넘겨주는 개념이다.
>
> **그럼 자바의 람다식은?**<br>
> 람다식 또한 실제로는 추상 메서드가 하나뿐인 인터페이스를 구현한 익명 객체를 깔끔하게 표현해 주는 것일 뿐이다. (메서드 같이 생겼지만 아무튼 람다식도 메서드는 아니라는 뜻이다.)

![image.png](image%202.png)

- Client의 역할은 템플릿 안에서 실행될 로직을 담은 콜백 오브젝트를 만든다.
- 만들어진 콜백은 Client가 템플릿의 메서드를 호출할 때 파라미터로 전달된다.

```java
  /* class UserDao */

  public void add(final User user) throws SQLException {
	  // 2. 만들어진 오브젝트를 이 파라미터에 전달된다.
    this.jdbcContext.workWithStatementStrategy(
	    // ~~~ 콜백 ~~~
	    // Connection c를 받아서 PreparedStatement를 만들어 리턴하는 과정
	    c -> {
        PreparedStatement ps = c.preparedStatement(
          "insert into users(id, name, password) values(?,?,?)"
        );

        ps.setString(1, user.getId());
        ps.setString(2, user.getName());
        ps.setString(3, user.getPassword());

				// 1. 콜백 오브젝트를 만든다.
        return ps;
      }
    );
  }
```

- 템플릿은 정해진 작업 흐름에 따라 진행하다가, 내부에 생성된 참조 정보를 가지고 콜백 오브젝트의 메서드를 호출한다.

```java
  /* class JdbcContext */

  public void workWithStatementStrategy(StatementStrategy stmt) throws SQLException {
    Connection c = null;
    PreparedStatement ps = null;

    try {
	    // 작업 진행중...
      c = this.dataSource.getConnection();

      // 콜백 오브젝트 메서드 호출, 작업을 수행 후 다시 값 반환.
      ps = stmt.makePreparedStatement(c);
      ps.executeUpdate();

    } catch (SQLException e) {
    // 후처리... 후 최종 결과를 클라이언트(UserDao)에게 다시 돌려주기도 한다.
```

**조금 복잡해 보이지만 DI 방식의 전략 패턴 구조라고 생각하면 된다.**

![image.png](image%203.png)

![image.png](image%204.png)

### 콜백 분리와 재활용

반복되는 익명 클래스를 **executeSql()** 메서드로 분리했다. 근데 UserDao에서만 사용하기는 아쉽지 않은가?
아까 전체 Dao에 공유할 수 있는 JdbcContext 클래스를 만들었으니 옮겨주도록 하자.

```java
public class JdbcContext {
	...
	public void executeSql(final String query) throws SQLException {
		workWithStatementStrategy(익명 클래스 or 람다식)
	}
}
```

### 템플릿/콜백의 응용

템플릿/콜백 패턴의 후보는 `try/catch/finally` 블록을 사용하는 코드다.

**이런 코드가 한두 번 사용되는 것이 아니라 여기저기 자주 반복된다면, 템플릿/콜백 패턴을 적용하기 적당하다.**

---

## 스프링의 JdbcTemplate

스프링은 JDBC를 이용하는 Dao에서 사용할 수 있도록 다양한 템플릿과 콜백을 제공한다. → 대표적인게 **JdbcTemplate**이다.

### udpate()

![image.png](image%205.png)

JdbcTemplate의 콜백은 **PreparedStatementCreator 인터페이스의 createPreparedStatement()이다.**

```java
  public void add(final User user) throws SQLException {
	  // createPreparedStatement()임 아무튼
    this.jdbcTemplate.update(c -> {
      PreparedStatement ps = c.prepareStatement(
        "insert into users(id, name, password) values(?,?,?)"
      );

      ps.setString(1, user.getId());
      ps.setString(2, user.getName());
      ps.setString(3, user.getPassword());

      return ps;
    });
  }
```

위 사진의 종류를 보면 **String sql, Object**를 받을 수 있는 메서드도 있다.

```java
  public void add(final User user) {
    this.jdbcTemplate.update(
      "insert into users(id, name, password) values(?,?,?)",
      user.getId(), user.getName(), user.getPassword()
    );
  }
```

이렇게 초간단하게 줄일 수 있다.

### queryFonInt()

복잡한 이중 콜백을 간단하게 처리할 수 있다.

```java
public int getCount() {
	return this.jdbcTemplate.queryForInt("select count(*) from users");
}
```

### queryForObject()

ResultSetExtractor 콜백 대신 **RowMapper 콜백**을 사용한다.

```java
  public User findById(String id) {
    return this.jdbcTemplate.queryForObject("select * from users where id=?",
      new Object[]{id}, // SQL에 바인딩할 파라미터 값, 가변인자 대신 배열을 사용한다.
      (rs, rowNum) -> {
        User user = new User();
        user.setId(rs.getString("id"));
        user.setName(rs.getString("name"));
        user.setPassword(rs.getString("password"));
        return user;
      });
  }
```

queryForObject() 메서드는 `EmptyResultDataAccessException` 예외처리가 되어있다.

### query()

회원 전체를 조회하는 메서드를 만들어보자

```java
  public List<User> findByAll() {
    return this.jdbcTemplate.query("select * from users order by id",
      (rs, rowNum) -> {
        User user = new User();
        user.setId(rs.getString("id"));
        user.setName(rs.getString("name"));
        user.setPassword(rs.getString("password"));
        return user;
      });
  }
```

findById랑 비슷하다. → **재사용 가능한 콜백을 분리하자.**

### DI를 위한 코드 정리

#### **JdbcTemplate 빈 설정**

```java
@Configuration
public class DaoFactory {

  @Bean
  public DataSource dataSource() {
    SimpleDriverDataSource dataSource = new SimpleDriverDataSource();

    dataSource.setDriverClass(com.mysql.cj.jdbc.Driver.class);
    dataSource.setUrl("jdbc:mysql://localhost/springbook");
    dataSource.setUsername("root");
    dataSource.setPassword("1234");

    return dataSource;
  }

  @Bean
  public JdbcTemplate jdbcTemplate() {
    return new JdbcTemplate(dataSource());
  }
}
```

#### **생성자로 주입 받기**

```java
@Repository
public class UserDao {

  private final JdbcTemplate jdbcTemplate;

  @Autowired
  public UserDao(JdbcTemplate jdbcTemplate) {
    this.jdbcTemplate = jdbcTemplate;
  }
```

> DaoFactory에 UserDao 빈 설정하면, 나중에 여러 Dao 만들때마다 귀찮으니까…
> 해당 클래스를 Repository로 등록하고, 생성자 주입을 쓰는게 나을지도
>
> **특히 생성자 주입은 Spring에서 권장하는 방식이다.**
>
> 1.  final을 선언하면서 객체의 불변성을 보장한다.
> 2.  순환 참조를 방지할 수 있다. → 애플리케이션 구동 시점에서 바로 에러를 띄워줌
> 3.  테스트 good → 스프링 컨테이너가 없어도 직접 주입으로 테스트를 쉽게 할 수 있다.
