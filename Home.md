Welcome to the javascript wiki!

# 개인 자바 연습장 입니다.


* 공부용으로 만든 자바 wiki 입니다. ^^; 

## [기초](#basic)

### 관련링크모음
 - [JAVA API](http://docs.oracle.com/javase/8/docs/api/)
 - [이클립스](http://www.eclipse.org/downloads/)


```
class HelloTest{
	public static void main(String args[]){
		System.out.println("hello");
	}
}
```

### 자바실행단계
1.java 파일 만들기
- 클래스 명과 파일 명은 동일해야한다.
- 메인메소드

2.java 컴파일 하기
- javac HelloTest.java
- HelloTest.class 가 생성된다.

3.java 실행하기
- java HelloTest (확장자를 뺌)

### 식별자 - 네이밍
> 식별자는 클래스명, 메서드명, 변수명과 같이 서로를 구별하는 이름을 의미한다.

* 식별자란 프로그래밍을 하는 데 필요한 구성요소를 구별하는 이름
* 네이밍 작업이라고 볼 수 있다.

#### 클래스명을 정의하는 규칙
> 클래스(class)란 속성과 동작을 통해서 하나의 객체(object)를 만들기 위한 틀과 같다.

* 첫문자는 항상 대문자
* 하나 이상의 단어가 모여 클래스를 지정될 때는 단어의 첫문자들만 대문자로 표현 
```
class Java{}
class JavaTest{}
```

#### 상수명을 정의하는 규칙
> 상수란 프로그램이 끝나는 동안 값이 절대로 변경되지 않는 메모리 공간이다.

* 모든 문자가 대문자
* 하나의 이상의 단어는 _로 연결

```
JAVATEST;
JAVA_TEST:
```

#### 변수명, 메서드명을 정의하는 규칙
> 변수란 자료를 담을 수 있는 공간으로 변할 수 있다. 속성이라고도 한다.
> 메서드는 객체 자신, 또는 다른 객체의 속성을 변경하거나 자신의 크기에 변화를 주기 위한 행위, 타언어의 함수와 같다.

* 첫문자는 소문자로 표현한다.
* 단어가 연결 될 때 뒤에 오는 단어의 첫문자만 대문자로 표현
```
javaMethod();
java_method();
```