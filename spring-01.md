<!--
프레임워크
  : 특정한 목적에 맞게 프로그래밍을 쉽게 하기 위한 약속.

스프링
 : JAVA언어를 기반으로 다양한 어플리케이션을 제작하기 위한 약속된 프로그래밍 툴이다.

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

DI (Dependency Injection)와 IOC 컨테이너 (=spring)
B/C객체 외부(IOC 컨테이너)에 생성하여 A객체에 넣어준다.

스프링이란? 부품을 생성하고 조립하는 라이브러리 집학체라고 할 수 있다.

스프링을 적용한 프로젝트 예제
public static void main(String[] args) {    
  String configLocation = "classpath:applicationCTX.xml";   
  AbstractApplicationContext ctx = new GenericXmlApplicationContext(configLocation);   
  MyCalculator myCalculator = ctx.getBean("myCalculator", MyCalculator.class);   

getter, setter 필요

xml 파일
<beans>   
<bean id="calculator" class="com.javalec.ex.Calculator" />   
<bean id="myCalculator" class="com.javalec.ex.MyCalculator">   
  <property name="calculator">   
    <ref bean="calculator"/>   
  </property>   
  <property name="firstNum" value="10" />   
  <property name="secondNum" value="2"></property>   
</bean>   
</beans>   

<constructor-arg> 를 사용한 xml 파일 코딩
<bean id="student1" class="com.javalec.ex.Student">   
	<constructor-arg>   
		<value>홍길동</value>   
	</constructor-arg>   
	<constructor-arg>   
		<value>10살</value>   
	</constructor-arg>   
	<constructor-arg>   
		<value>3학년</value>   
	</constructor-arg>   
	<constructor-arg>   
		<value>20번</value>   
	</constructor-arg>   
</bean>   

constructor를 사용하기 위해선 setter가 아닌 아래 코드가 필요하다.   
public Student(String name, String age, String gradeNum, String classNum) {   
	this.name = name;   
	this.age =  age;   
	this.gradeNum = gradeNum;   
	this.classNum = classNum;   
}   

// 클래스 내에 코드 입력     
String configLocatioin = "classpath:applicationCTX.xml";   
AbstractApplicationContext ctx = new GenericXmlApplicationContext(configLocatioin);   
StudentInfo studentInfo = ctx.getBean("studentInfo", StudentInfo.class);   
studentInfo.getStudentInfo();   

DI 장점
자바 코드는 손을 대지 않고 xml 파일(스프링 설정 파일)에서 class 값만 바꿔주면 된다. (인터페이스 사용)

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

<bean id="student3" class="com.javalec.ex.Student">   
	<constructor-arg value="홍길자" />   
	<property name="height" value="126" />   
</bean>   
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
<bean id="student3" class="com.javalec.ex.Student" c:name="홍길자" p:height="126" />   

위 코드와 아래 코드가 동일. (쓰기 편한 쪽으로 골라쓰면 된다.)
단, 아래 코드를 사용하기 위해선 beans 태그 안에 아래 코드를 적어줘야한다.
xmlns:c="http://www.springframework.org/schema/c"   
xmlns:p="http://www.springframework.org/schema/p"   

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

String configLocation1 = "classpath:applicationCTX.xml";   
String configLocation2 = "classpath:applicationCTX1.xml";   
AbstractApplicationContext ctx = new GenericXmlApplicationContext(configLocation1, configLocation2);   // 위 xml 파일 2개를 모두 ctx로 받음   

JAVA를 이용한 DI 설정 방법
@Configuration   // '스프링 설정에 사용되는 클래스' 라고 명시해주는 어노테이션    
public class 클래스명 {   

	@Bean   // 객체 생성   
	public Student student1() {   
	}   

xml과 JAVA를 같이 사용   
@ImportResource("classpath:applicationCTX.xml")   // 클래스 위에 명시   

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

생명 주기(life cycle)와 범위(scope)   

스프링 컨테이너 생명 주기   
GenericXmlApplicationContext ctx = new GenericXmlApplicationContext();   // 스프링 컨테이너 생성    
ctx.load("classpath:applicationCTX.xml");   // 스프링 컨테이너 설정   
ctx.refresh();   // 스프링 컨테이너 생성할 때 설정을 안 하고 위 코드처럼 load()를 사용하여 따로 설정하면 반드시 refresh()를 해줘야 함.   
Student student = ctx.getBean("student", Student.class);   // 스프링 컨테이너 사용1   
System.out.println("이름 : " + student.getName());   // 사용2   
System.out.println("나이 : " + student.getAge());   // 사용3   
ctx.close();   // 스프링 컨테이너 종료   


스프링 빈 생명 주기

implements InitializingBean, DisposableBean   
// 빈 초기화 과정에서 호출된다. ctx.refresh();   
@Override      
public void afterPropertiesSet() throws Exception {     
}   

// 빈 소멸 과정에서 호출된다. ctx.close();   
@Override   
public void destroy() throws Exception {   
}   
 

어노테이션 이용   
@PostConstruct   // 빈 초기화 과정에서 호출했으면 하는 메소드 위에 어노테이션 명시   
 : 빈 초기화 과정에서 호출   

@PreDestroy   
 : 빈 소멸 과정에서 호출   


스프링 빈 범위(scope)
<bean id="student" class="com.javalec.ex.Student" scope="singleton">  // scope 명시 안 해도 singleton이 default 값이다.   

Student student1 = ctx.getBean("student", Student.class);   
Student student2 = ctx.getBean("student", Student.class);   
위의 student1, student2의 객체는 같은 개체이다. 객체를 빈에서 만들었기 때문.

-->