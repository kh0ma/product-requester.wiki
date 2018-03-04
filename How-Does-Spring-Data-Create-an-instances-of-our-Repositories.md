So. First of all it uses Spring AOP Proxy Factory (see [ProxyFactory](https://docs.spring.io/spring/docs/current/javadoc-api/org/springframework/aop/framework/ProxyFactory.html)), that is enabling a feature to create proxy instance (see [Proxy](https://docs.oracle.com/javase/8/docs/api/java/lang/reflect/Proxy.html)).

It sets target (e.g. `SimpleJpaRepository` annotated as `@Repository`) and says what interfaces proxy should use.
 And of course in this list of interfaces should be our interface annotated as `@Repository`. 
Finally it set in which `ClassLoader` is needed to load created proxy. 

And you maybe ask what is profit about it? Assume that you need inject bean of interface that is not implemented in our app. When your app is going to start it'll get an exception `no such bean`.
![](http://joxi.net/brRJZe5CQlYV0r.jpg)