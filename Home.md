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
	3. Settre injection using properties file
	
3. Bean Scope
	1. Lifecycle of the bean
		- How long does bean live
		- How many instances are created
			- Singleton
				Only one reference is created and return every one request to that bean
			- prototype
				Every type new reference created for each requst of bean
			
		- How is the bean shared
	
	2. Bean hook
	
4. Annotation
	1. @Component annotation. @Component("Student")
	2. <context:component-scan base-package="className"/>
	3. default bean id in @component
	4. Autowire Injection
		- Constructor Injection
			- Object injection using className
			- Object injection using interface name - One class implementation of interface
			- Object injection using interface name - TWO class implementation of interface - Exception.
			- @Autowired should be written for only one constructor
			- precedence will be given to constructor who has autowired written
		- 

Effective Spring

	1. Always try to make constructors private.
	2. Mention "@Autowired" annotation for constructor injection (even if it is not required for Spring 4.3 and above	)