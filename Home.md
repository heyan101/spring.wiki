Spring

1. bean

官方定义：Bean 是 Spring 装配的组件模型，有点类似微软的 COM 的概念，一切实体类都可以配置成一个 Bean，进而
可以在其他 Bean 中使用，一个 Bean 也可以不是指定的实体类，这就是抽象 Bean

个人理解：一个对象可以看做一个 bean，相当于一个句柄

2 bean 的标识

2.1 bean 的名称

除 '&','、','' 及空格以外的所有可见字符组成，若没有指定 bean 的 name，系统将会把 Bean 的
类型全名（class 属性的值）作为 Bean 的名称

2.2 bean 标签中 id 和 name 的区别

id 是 bean 的唯一标识，且在 XML DTD 或者 Schema 中作为一个真正的 XML 元素的 ID 属性被标记，所以 XML 解析器
能够在其他元素指向它的时候进行一些额外的校验

name 属性可以指定一个或者多个名称，各个名称之间用逗号或者分号隔开，第一个默认是标识名称，后面的自动成为这个
bean 的别名

2.3 Bean 的作用域

直接在配置文件中指定类的作用域，目前有5中类型，分别如下：

2.3.1 singleton：
IOC 容器中只会有一个共享的 Bean 实例，并且所有对 Bean的请求，只要 Id 与该 Bean定义相匹配，则只会返回
bean的同一实例，这个实例会被缓存到单例缓存（single cache）中。

配置实例：
    <bean id="role" class="spring.chapter2.Role" scope="singleton" /> 或者
    <bean id="role" class="spring.chapter2.Role" singleton="true" />
    
2.3.2 prototype:
prototype 作用域部署的 Bean，每一次请求(将其注入到另一个 Bean中，或者以程序的方式调用容器的 getBean()方法)都会
产生一个新的 Bean实例，有一个很重要的地方， Spring 不能对一个 protorype Bean 的整个生命周期负责，容器在初始化、
配置、装饰或者装配玩一个 prototype 实例后，将它交给客户端，之后就不会再管了

2.3.3 request
表示针对每一次 HTTP请求都会产生一个新的 Bean，且该 Bean仅在当前 HTTP request内有效。

使用 request、session、global session 的时候首先要在初始化 Web的 web.xml 中进行如下配置：
如果使用的是 Servlet 2.4 及以上的 Web容器，那么仅需要在 Web应用的 XML声明文件 web.xml中增加下面ContextListener
    <web-app>
        ...
        <listener>
            <listener-class>org.spring.framework.web.context.request.RequestContextListener</listener-class>
        </listener
        ...
    </web-app>

如果使用的是 Servlet 2.4 以前的容器，那么要使用一个 javax.servlet.Filter 来实现：
    <web-app>
        ...
        <filter>
            <filter-class>org.springframework.web.filter.RequestContextFilter</filter-class>
        </filter>
        <filter-mapping>
            <filter-name>requestContextFilter</filter-name>
            <url-pattern>/*</url-pattern>
        </filter-mapping>
        ...
    </web-app>
接着就可以配置 Bean的作用域了：
    <bean id="role" class="spring.chapter2.Role" scope="request" />
    
2.3.4 session(会话)
表示针对每一次 HTTP请求都会产生一个新的 Bean，同时该 Bean仅在当前 HTTP session 内有效。

配置实例：与 request 配置实例的前提相同，配置好 web.xml 后就可以进行 spring 的配置：
    <bean id="role" class="spring.chapter2.Role" scope="session" />
    
2.3.5 global session
global session 作用域类似于标准的 HTTP session作用域，不过它仅仅在基于protlet 的 Web应用中才有意义，
Protlet 规范定义了全局 session的概念，它被所有构成某个 protlet Web应用的各种不同的 protlet 所共享。
在 global session作用域中定义的 Bean被限定于去全局 protlet session 的生命周期范围内。如果在 Web中使
用 global session作用域来标识 Bean，那么 Web会自动当成 session类型来使用

配置实例：与 request 配置实例的前提相同，配置好 web.xml 后就可以进行 spring 的配置：
    <bean id="role" class="spring.chapter2.Role" scope="global session" />
    
2.3.6 自定义 Bean装配作用域
在Spring 2.0以后可以自定义作用域，甚至可以重新定义已有的作用域(但是不能覆盖 singleton 和 prototype)，
Spring 的作用域由接口 org.springframework.beans.factory.config.Scope 来定义，自定义作用域只需要实现
该接口即可，下面是一个实例：

创建一个线程的 scope，该 scope表示在一个线程中有效，代码如下：
package spring.chapter2.scope;

import java.util.HashMap;
import java.util.Map;

import org.springframework.beans.factory.ObjectFactory;
import org.springframework.beans.factory.config.Scope;

public class MyScope implements Scope {
	@SuppressWarnings("rawtypes")
	private final ThreadLocal threadScope = new ThreadLocal() {
		protected Object initialValue() {
			return new HashMap();
		}
	};
	@Override
	public Object get(String name, ObjectFactory<?> objectFactory) {
		Map scope = (Map) threadScope.get();
		Object object = scope.get(name);
		if (object == null) {
			object = objectFactory.getObject();
			scope.put(name, object);
		}
		return object;
	}
	@Override
	public Object remove(String name) {
		Map scope = (Map) threadScope.get();
		return scope.remove(name);
	}
	@Override
	public void registerDestructionCallback(String name, Runnable callback) {}
	@Override
	public Object resolveContextualObject(String key) {
		return null;
	}
	@Override
	public String getConversationId() {
		return null;
	}

}
通过 get方法将类实例添加到一个线程的map中，使用 remove方法从线程中移除该 Bean，定义完 Scope后就可以
在配置文件中通过 CustomScopeConfigurer类注册 scope，如下：
<?xml version="1.0" encoding="UTF-8"?>

<beans xmlns="http://www.springframeword.org/schema/beans" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instace"
    xmlns:aop="http://www.spring.framework.org/schema/aop"
    xsi:schemaLocation="http://www.springframeword.org/schema/beans_http://www.springframework.org/schema/beans/spring-beans-4.2.xsd
    http://www.springframework.org/schema/aop http://www.springframework.org/schema/aop/spring-aop/spring-aop-4.2xsd" >

    <bean class="org.springframework.beans.factory.config.CustomScopeConfigurer" >
        <property name="scopes" >
            <map>
                <enter key="thread" value="spring.chapter2.scope.MyScope" />
            </map>
        </property>
    </bean>
    
    <bean id="role" class="spring.chapter2.Role" scope="thread" >
        <property name="name" value="Mary" />
        <aop:scoped-proxy/>
    </bean>    
</beans>
首先配置一个 CustomScopeConfigurer实体，将自定义的scope注册到 CustomScopeConfigurer中，接着使用<aop:scoped-proxy/> 
就完成了自定义 Scope注册
