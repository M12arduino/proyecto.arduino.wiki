Desgraciadamente, spring no soporta pasar como parámetro listas de objetos que no sean primitivos.
Por tanto, será necesario crear una clase ClasseForm con los parámetros que nos interesen, véase el caso de Equipo, que consta de una id_equipo long, un string nombre y (realmente), una lista de Trabajadores.

Para enviar al controlador, no podemos pasar la lista de objetos, así que crearemos la clase formulario con una lista de strings que contenga un campo de referencia que usaremos luego en el controlador para recoger el objeto.

 public class EquipoForm {
    private long id_equipo;
    private String nombre;
    private List<String> nifs;

Al insertar un equipo, podemos buscar los trabajadores mediante la lista de nifs que nos acaba de llegar y el método adecuado en el servicio.

**Nota:** Si el tipado de objetos en la petición está mal realizado, el error que se obtiene es petición sintácticamente incorrecta.

  `   @RequestMapping("insertar")public ModelAndView insertarEquipo(EquipoForm eq){

 [...]

         for (String str : eq.getNifs()){   
      
             //Buscar trabajador segun datos del formulario

             treb = sT.buscaTrabajador(str);

             //Programacion defensiva

             res.addTrabajador(treb);

             //Actualizar Trabajador

             sT.actualizaTrabajdor(treb);

         }

  [...]`