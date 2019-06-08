Welcome to the java-spring-learnings wiki!

1. Inversion of Control (Object Creation and life cycle management)
	1. ClassPathApplicationContext
	2. getBean("beanName") and type cast beanName
	3. getBean("beanName",Class.class) - Send type in argument
	4. scope of bean - singleton(by default) or prototype
	5. private constructor class bean creation
2. Dependency injection
	1. Constructor injection - constructor-arg (String as well as new object)
	2. Setter injection - <property name="variableName" value="variableValue">


Effective Spring
	1. Always try to make constructors private