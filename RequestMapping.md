La anotación RequestMapping es muy importante en el modelo de anotaciones de spring. 
Esta anotación es la que indica a que petición responde a que controlador y que función que ejecutará.

Se puede utilizar anidación, indicando que la base del controlador es /robot y definir dos métodos, por ejemplo /alta e /instertar.

El controlador Alta devuelve una vista y el contolador insertar recoge los datos de esta vista y los inserta en la base de datos.

Por tanto, al escribir en el navegador localhost:8080/aplicacion/robot/alta.[extension_configurada] nos redirigirà al metodo formularioInicial del controlador robot, que tiene includia dicha anotación.


@Controller
@RequestMapping("/robot")
public class ControllerRobot {

    private ServiceRobot sR = new ServiceRobot();

    @RequestMapping("/alta")
    public ModelAndView formularioInicial() {
        ModelAndView mV = new ModelAndView("robotAlta", "command", new RobotForm());
        mV.addObject("estados", EstadoRobot.values());
        return mV;
    }

    @RequestMapping(value = "/insertar")
    public ModelAndView addRobot(RobotForm rf) {
        try {
            Robot r = new Robot();
            r.setId_robot(rf.getId_robot());
            r.setNombre(rf.getNombre());
            r.getUbicacion().setLugar(rf.getLugar());
            r.getUbicacion().setCoorX(rf.getCoorX());
            r.getUbicacion().setCoorY(rf.getCoorY());
            r.setEstado(rf.getEstado());
            Robot rob = sR.insertarRobot(r);
            ModelAndView mV = new ModelAndView("detalleObjeto");
            mV.addObject("objeto", rob);
            return mV;
        } catch (HibernateException he) {
            System.out.println(he.getMessage());
            return new ModelAndView("error");
        }
    }