# Spring Framework
* **Dependency Injection** is an Interface class `Shape` to create an object and that object has a method `drawMethod(shape type)` which takes implemented classes `Triangle & Circle` object as a parameter to handle the request dynamically. [Understanding Dependency Injection](https://youtu.be/GB8k2-Egfv0)
* Spring relies on `spring.xml`
***
## Setup
* Eclipse -> new Java project;
* Create `User Library` and name it as `Spring` and import all spring jar's along with apache-commons-lang jar;

***
### Basic BeanFactory with ApplicationContext
* Create `spring.xml` in the root directory add DTD definition to the XML. 
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE beans PUBLIC "-//SPRING//DTD BEAN 2.0//EN"
        "http://www.springframework.org/dtd/spring-beans-2.0.dtd">
<beans>
   <bean id="triangle" class="org.shangan.Triangle"></bean>
</beans>
```
* Create a class `DrawingApp` with a void main method; 
```java
public class DrawingApp {
  public static void main(String[] args) {
        System.out.println("Drawing APP");
	ApplicationContext factory = new ClassPathXmlApplicationContext("spring.xml");
	Triangle triangle = (Triangle) factory.getBean("triangle");
	triangle.draw();
  }
}
```
* Create a class `Triangle` with a void main method; 
```java
public class Triangle {
   public void draw() {
	System.out.println("Triangle Draw Method");
   }
}
```
### ApplictionContext with Property initialization
* Modify `Triangle` class with to class Member X & Y
```java
public class Triangle {
private Integer X;
private Integer Y;

public Integer getX() {
	return X;
}
public void setX(Integer x) {
	X = x;
}
public Integer getY() {
	return Y;
}
public void setY(Integer y) {
	Y = y;
}
public void draw() {
	System.out.println("Triangle Draw Method");
	System.out.println("Point X:" + this.getX() + " Y: "+this.getY());
}
}
```
* Modify the Bean in `spring.xml`
```xml
<bean id="triangle" class="org.shangan.Triangle">
   <property name="X" value="0"></property>
   <property name="Y" value="20"></property>
</bean>
```
### ApplictionContext with Constructor injection
* `Triangle.java`
```java
public Triangle(Integer x, Integer y) {
	this.X = x;
	this.Y = y;
}
```
* `spring.xml` - constructor-arg accepts `type`,`index`
```xml
<bean id="triangle" class="org.shangan.Triangle">
	<constructor-arg index="1" value="0" />
	<constructor-arg index="0" value="20" />
</bean>
<! -- or -->
<bean id="triangle" class="org.shangan.Triangle">
	<constructor-arg type="java.lang.Integer" value="0" />
	<constructor-arg type="java.lang.Integer" value="20" />
</bean>
```
### Object Injection
* Create a class `Point` with X and Y class members
* `Triangle.java`
```java
private Point PointA;
public Point getPointA() {
	return PointA;
}
public void setPointA(Point pointA) {
	PointA = pointA;
}
public void draw() {
	System.out.println("Point X:" + PointA.getX() + " Y: " + PointA.getY());
}
```
* `spring.xml`
```xml
<bean id="triangle" class="org.shangan.Triangle">
   <property name="PointA" ref="zeroPoint"/>
</bean>
<bean id="zeroPoint" class="org.shangan.Point">
    <property name="X" value="0"/>
    <property name="Y" value="0"/>
</bean>
```