Librerias necesarias:

spring-security-config-3.1.0.RELEASE
spring-security-core-3.1.0.RELEASE
spring-security-taglibs-3.1.0.RELEASE
spring-security-web-3.1.0.RELEASE

Ficheros XML que se van a tocar:

web.xml

Ficheros XML a añadir:

security-app-context.xml
spring-database.xml

PRIMERO deberemos incluir estos 2 ficheros nuevos en el web.xml

<context-param> 
        <param-name>contextConfigLocation</param-name>
        <param-value>/WEB-INF/applicationContext.xml
            /WEB-INF/security-app-context.xml
            /WEB-INF/spring-database.xml</param-value>
</context-param>

También tendremos que crear un filtro en el mismo web.xml

<filter>
        <filter-name>springSecurityFilterChain</filter-name>
        <filter-class>org.springframework.web.filter.DelegatingFilterProxy</filter-class>
</filter>

<filter-mapping>
        <filter-name>springSecurityFilterChain</filter-name>
        <url-pattern>/*</url-pattern>
</filter-mapping>

El contenido de los nuevos ficheros sera:

spring-database.xml

<beans xmlns="http://www.springframework.org/schema/beans"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://www.springframework.org/schema/beans
	http://www.springframework.org/schema/beans/spring-beans-3.0.xsd">

	<bean id="dataSource"
		class="org.springframework.jdbc.datasource.DriverManagerDataSource">

		<property name="driverClassName" value="org.postgresql.Driver" />
		<property name="url" value="jdbc:postgresql://localhost:5432/proyecto" />
		<property name="username" value="hibernate" />
		<property name="password" value="hibernate" />
	</bean>
</beans>

En este fichero tenemos la conexión con la bbdd, en este caso postgresql.

security-app-context.xml

<beans:beans xmlns="http://www.springframework.org/schema/security"
             xmlns:beans="http://www.springframework.org/schema/beans"
             xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
             xsi:schemaLocation="http://www.springframework.org/schema/beans
 http://www.springframework.org/schema/beans/spring-beans-3.0.xsd
 http://www.springframework.org/schema/security
 http://www.springframework.org/schema/security/spring-security-3.1.xsd">
 
    <http use-expressions="true">
 
        <access-denied-handler error-page="/accesoDenegado" />
        <intercept-url pattern="/login*" access="isAnonymous()" />
        <intercept-url pattern="/invalidCredentials*" access="isAnonymous()" />
        <intercept-url pattern="/**" access="isAuthenticated()" />
 
        <!-- <intercept-url pattern="/admin" access="hasRole('rol_admin')"/> -->

        <form-login
            login-page="/login.htm" 
            default-target-url="/main.htm"
            authentication-failure-url="/invalidCredentials.htm" />
        <!--   username-parameter="username" password-parameter="password" --> 
        <!--  <logout /> -->
        <logout logout-success-url="/login.htm" />
    </http>

    <authentication-manager>
        <authentication-provider>
            <user-service>
                <user name="admin" password="admin1" authorities="LEADER" />
            </user-service>
        </authentication-provider> 
 
        <!-- authentication from database -->
        <authentication-provider>
            <jdbc-user-service data-source-ref="dataSource"
                users-by-username-query="select nombre,password, COUNT(id_trab) from trabajador where nombre=? GROUP BY id_trab"
                authorities-by-username-query="Select nombre, categoria from trabajador where nombre=?" />
        </authentication-provider>
    </authentication-manager>  
< /beans:beans>

En este fichero se configuran varias cosas:

Las urls del login (pagina de logi, error, correcto):

<form-login
            login-page="/login.htm" 
            default-target-url="/main.htm"
            authentication-failure-url="/invalidCredentials.htm" />
        <!--   username-parameter="username" password-parameter="password" --> 
        <!--  <logout /> -->
<logout logout-success-url="/login.htm" />

Los permisos generales de acceso a la app:

<access-denied-handler error-page="/accesoDenegado" />
<intercept-url pattern="/login*" access="isAnonymous()" />
<intercept-url pattern="/invalidCredentials*" access="isAnonymous()" />
<intercept-url pattern="/**" access="isAuthenticated()" />

Los usuarios, tanto los locales como los que ira a buscar a la BBDD mediante la consulta indicada:

<authentication-manager>
        <authentication-provider>
            <user-service>
                <user name="admin" password="admin1" authorities="LEADER" />
            </user-service>
        </authentication-provider> 
 
        <!-- authentication from database -->
        <authentication-provider>
            <jdbc-user-service data-source-ref="dataSource"
                users-by-username-query="select nombre,password, COUNT(id_trab) from trabajador where nombre=? GROUP BY id_trab"
                authorities-by-username-query="Select nombre, categoria from trabajador where nombre=?" />
        </authentication-provider>
</authentication-manager>

Por ultimo el formulario de login tiene este aspecto:
<source>
<%@page contentType="text/html" pageEncoding="UTF-8"%>
<!DOCTYPE HTML>
<html>
<head>
    <meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.6/css/bootstrap.min.css" >
    <title>Arduino Central Web</title>
</head>
<body>
<div class="container">
    <br /><br />
    <div class="col-md-3"></div>
    <div class="col-md-6">
        <form action="j_spring_security_check" method="POST" role="form" >
            <div class="form-group">
                <label for="username">Usuario: </label>
                <input id="username" class="form-control" name="j_username" type="text" />
            </div>
            <div class="form-group">
                <label for="password">Contraseña: </label>
                <input id="password" class="form-control" name="j_password" type="password" />
            </div>      
            <br /><br />
            <input type="submit" class="btn btn-default btn-block" value="Iniciar sesión"/>
        </form>
    </div>
    <div class="col-md-3"></div>
</div>
</body>
</html>
</source>