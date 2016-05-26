Se colocan en la carpeta Views dentro de WEB-INF. El formato de las vistas siempre serà .jsp

Para enviar variables al controlador, necesitamos que antes se hayan declarado los objetos en la vista. Para el ejemplo anterior:

   <form:form action="${base}/trabajador/insertar.htm" method="POST">
        NIF: <form:input path="nif" />
        Nombre: <form:input path="nombre" />
        Movil: <form:input path="movil" />
        Password: <form:input path="password" />
        Categoria: 
        <form:select path="categoria">
            <form:options items="${categorias}" />
        </form:select>
        <input type="submit" value="Send"/>
    </form:form>
En este caso y como es un objeto trabajador, spring lo encuentra automàticamente, si hubieran diversos formularios se podria utilizar el atributo form modelAttribute o commandName. Se puede cargar diretamente una lista con el tag