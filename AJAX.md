# Ajax

Para la correcta interpretación de este contenido, es probable que se quiera ver el apartado JSON.

Para Realizar una llamada Ajax, igual que en el caso de los formularios, a veces puede resultar útil crear una clase específica para realizar la petición, Un ejemplo puede ser robot, que tiene como clase embedded ubicación

 Public class RobotForm {

    // ATTR
    private Long id;
    private String id_robot;
    private String nombre;
    private String lugar;
    private float coorX;
    private float coorY;
    private EstadoRobot estado;
    private EstadoRobot estadoSearch;
    //GETTERS + SETTERS

Usaremos esta clase como objeto JSON desde el Javascript, es decir, crearemos un objeto javascript con el mismo nombre en las propiedades que el objeto formulario anterior (aunque, como en el ejemplo, podemos omitir los atributos que queramos).
Una vez tengamos un objeto idéntico al java, lo pasaremos a un String JSON y realizaremos la petición AJAX.
Es importante marcar el atributo processData: false para que el controlador JAVA procese los datos de la petición como JSON y no como String.

 var data = {};
 data.id_robot = $("#id_robotSearchVal").val();
 data.nombre = $("#nombreSearchVal").val();
 data.lugar = $("#lugarSearchVal").val();
 data.estado = $("#estadoSearchVal").val();
 var jsonStr = JSON.stringify(data);
 $.ajax({
        url: getBasePath() + "robot/buscarRobot.htm",
        type: "POST",
        data: jsonStr,
        contentType: "application/json; charset=utf-8",
        cache: false,
        processData: false,
        success: gestionaResultadoAjax,
        error: function (xhr) {
            var err = eval("(" + xhr.responseText + ")");
            alert(err.Message + "error");

        },
        beforeSend: function () {
            $(".datatable-form .waiting_wrapper").show();
        },

Este es el Controlador que recibe la peticion robot/buscarRobot.htm,  La anotación @ResponseBody es necesaria para que el Controlador devuelva la petición http automáticamente , con el return del método codificado en ella.
El Atributo @RequestBody indica que recibiremos un objeto JSON de este tipo, spring automáticamente parseará el objeto y creara una nueva instancia de objeto JAVA Con la que podremos trabajar.

Al final de las Operaciones, devolveremos un JSON que se puede tratar con normalidad en javascript.

    @RequestMapping(value = "/buscarRobot", method = RequestMethod.POST)
    public @ResponseBody String buscaRobotAjax(@RequestBody RobotForm rf) {
        String id_robot = rf.getId_robot();
        String nombre = rf.getNombre();
        String lugar = rf.getLugar();
        EstadoRobot estado = rf.getEstado();
        if (estado == EstadoRobot.INDEFINIDO) estado = null;
        String response = null;
        List<Robot> rob = sR.listarRobots("id_robot",id_robot,"nombre",nombre,"lugar",lugar,"estado",estado);
        if(rob !=null){
                   try {
             ObjectMapper mapperObj = new ObjectMapper();
             response = mapperObj.writeValueAsString(rob);
        } catch (IOException ex) {
            response = ex.getMessage();
        } 
        }else{
            response = null;
        }

        return response;
    }