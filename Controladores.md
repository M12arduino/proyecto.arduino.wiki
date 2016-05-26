La Base de spring, los mètodos pueden devolver ModelAndView o un String con el nombre de la vista, el framework intentará interpretar que es lo que le estamos pidiendo. Por convenio, en este proyecto usaremos un return de ModelAndView. El primer parámetro es el nombre del objeto que usaremos (rellenaremos) en la vista, en caso de que sea un new usaremos "command" , el último paràmetro es el tipo de objeto. Si pasamos una lista, podemos obviar el "command".

se asignará un RequestMapping para la clase controlador (/trabajador), i un RequestMapping inferior para cada uno de los métodos.

EJ:

@Controller @RequestMapping("/trabajador") public class ControllerTrabajador {

private ServiceTrabajador sT = new ServiceTrabajador();

@RequestMapping("/alta")

public ModelAndView formularioInicial() {

    ModelAndView mV = new ModelAndView("trabajadorAlta","command",new Trabajador());

    mV.addObject("categorias", CategoriaTrabajador.values());

    return mV;

}


 @RequestMapping(value = "/insertar")

 public ModelAndView addTrabajador(Trabajador trabajador) { 

 try{ 

 sT.insertarTrabajador(trabajador); 

 }catch(HibernateException he){

  System.out.println(he.getMessage()); 

 } 

 return new ModelAndView("welcome");
