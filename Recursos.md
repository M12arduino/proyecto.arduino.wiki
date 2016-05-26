Los recursos como css imagenes o librerías (bootstrap,jquery...) se utilizan desde cualquier lado accediendo mediante su ruta desde resources:

resources/libs/bootstrap.min.css

Para incluir directamente estos ficheros en una vista:

        <link rel="stylesheet" href="${base}/resources/styles/CrudGeneral.css"/>
        <script type="text/javascript" src="${base}/resources/libs/jquery-2.2.3.js"></script>

Para crear la variable ${base}, que siempre aplicará al src de nuestra aplicación, se utiliza la siguiente sentencia:

       <c:set var="base" value="<%=request.getContextPath()%>" scope="session" />
