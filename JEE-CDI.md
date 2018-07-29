JEE 7 CDI 2.x Practice Project.

				CDI – Annotations
Inject – Makes POJO a bean

Vetoed – Type or package may be prevented from being considered a bean.

Named – Assigns a EL name for the bean.

PostConstruct - Callback method after bean creation.

PreDestroy – Callback method before starting to destroy a bean.

Default - This is by implicitly applied by default as qualifier.

Qualifier – To mark the bean with special qualification.

Nonbinding – To mark a field that it is not part of qualifier, while determining bean qualification.

Produces – Produces a bean for non-bean class. Produces a runtime implementation of eligible bean.

   InjectionPoint* - Provides the metadata about the injection point to the object being injected into.
Disposes – Disposes the @Produces bean.

Scope – Specifies the scope of bean.

Alternative – Alternative beans. Must be enabled in beans.xml file

Scopes:

          ApplicationScoped – Entire duration of application.
          SessionScoped – Entire duration of a session.
          ReuqestScoped – For a single request
          ConversationScoped – Associated with user, spans multiple requests 
                               and is demarcated programatically by the application.
          Dependent (Default scope) – this scope starts with bean injection 
                               and ends with bean removal.

Interceptors:

1. Interceptor 			-	Cross-cutting functionality. This class is annotated with @Interceptor.
						It has method(s) annotated with @AroundConstruct and/or @AroundInvoke.
2. Interceptors 		– 	For chaining the one or more interceptors
3. ExcludeClassInterceptors 	– 	Excludes method(s) from the interceptors declared at the class level.
4. InterceptorBinding 		– 	Binds the interceptor class(es) with intercepted class.
					Notice that this needs @Interceptor annotation while binding
					interceptor POJOs(#1 in this list).
5. Interceptor			-	This annotation links the InterceptorBinding(#4) to the interceptor(#1)
6. Transactional 		– 	Provides transactional interception.
7. Priority 			– 	Prioritizes the order of interceptor methods order.
8. AroundConstruct 		- 	Gets invoked when the constructor is called.
9. AroundInvoke 		- 	Gets invoked when the method is called.
10. AroundTimeout (for ejb timers)- 	used to intercept time outs of EJB timers along with a way 
						to obtain an instance of the Timer being intercepted 
						(via javax.interceptor.InvocationContext.getTimer())
Decorators:

1.Decorator
2.Delegate


Interceptor, Decorators must be enabled explicitly in beans.xml file

Events:

1. Event* - Event object
2. fire - fires the event synchronously.
3. fireAsync - Fires the event asynchronously.
4. Observes - Observes the event.
5. ObservesAsync - Observes the event asynchronously.
6. WithAnnotations – Applies only to the event parameters.
7. Priority – Prioritizes the order of event notification.
			Priority applies only to events fires synchronously.
			
			fire <-> observes
			fireAsync <-> observesAsync


There are two ways to enable scanning of CDI beans, in a given application:
                
                1. Adding beans.xml file under the META-INF directory or under the WEB-INF directory of the application
                          The bean-discovery-mode attribute should have one of the three possible values.
                              all        -         all components are processed
                              annotated  -         only components with a class-level annotation are processed
                              None       -         CDI is effectively disabled. This comes in very handy if you have 
                                                   another DI system that uses annotations such as Guice or Spring 

                 2. Do not have beans.xml file.
                         If the application doesn't find beans.xml file, it will enable all the bean classes with class 
                         level annotations. That means, it takes bean-discover-mode=annotated by default.
