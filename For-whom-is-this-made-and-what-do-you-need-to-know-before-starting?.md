At Jyraf, there is quite a high entry barrier, despite my efforts to simplify many aspects. The entire library is built around [reactor-core](https://github.com/reactor/reactor-core), which you may have encountered in Spring if you've worked with [WebFlux](https://github.com/spring-projects/spring-framework/tree/main/spring-webflux) or [RSocket](https://github.com/rsocket/rsocket-java). Therefore, you need to know what it is and how to use it!
***
The foundation of Jyraf is dependency injection, the implementation of which at the output is very similar to [AnnotationBasedSpringContext](https://docs.spring.io/spring-framework/reference/core/beans/annotation-config.html), only greatly simplified. More detailed information awaits you further if you are ready.
***
It's important to mention that in many ways, Jyraf relies on other libraries, so you will often see references to them.
***
To sum up, to work with Jyraf, you need to be at least a confident junior Java developer and have experience with Spring and Reactor. Otherwise, using Jyraf may not be the solution for you.