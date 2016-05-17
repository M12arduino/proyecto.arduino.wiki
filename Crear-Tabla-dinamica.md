Existe un jsp 'tableMaker.jsp' que funcionará con cualquier List de objetos que implementen la interfaz 'Maketable'.

Es decir: los objetos contenidos deberán incluir 2 métodos para poder ser tratados:
El método getFields(), que devuelve un List de aquellos campos que queremos que salgan en la tabla (para el thead).
El método getInfo(), que devuelve los valores de los campos especificados arriba.

El controlador deberá devolver un ModelAndView hacia el jsp que se quiera con la instrucción siguiente:
mV.addObject("listado", VARIABLE); 
En donde VARIABLE es un objeto LIST devuelto de la clase 'ServiceObject' que realizará las consultas que se requieran.

El include codifica una sola tabla sin más elementos DOM.
Ejemplo para trabajadores:
-------------------------------------------------------------------------------
CONTROLLER TRABAJADOR
    private ServiceTrabajador sT = new ServiceTrabajador();
    @RequestMapping(value = "/tabla")
    public ModelAndView printTable() {
        ModelAndView mV = new ModelAndView("welcome");
        mV.addObject("listado", sT.listaTrabajadores());
        return mV;
    }
-------------------------------------------------------------------------------
MODEL TRABAJADOR
    @Override
    public List<String> getFields() {
        return new ArrayList(Arrays.asList("Nif", "Nombre", "Movil", "Categoria", "Equipo"));
    }
    
    @Override
    public List<String> getInfo() {
        return new ArrayList(Arrays.asList(nif, nombre, movil, categoria.toString(), equipo.getNombre()));    
    }
-------------------------------------------------------------------------------
VISTA
    <body>
        <jsp:include page="tableMaker.jsp"></jsp:include>
    </body>
-------------------------------------------------------------------------------