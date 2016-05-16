(En caso de ir ampliando la información, se pueden crear pàginas correspondientes a cada item, así mismo, si alguien descubre algo sería interesante que lo compartiera aquí)

# METODOLOGÍA BÁSICA SPRING

## RECURSOS

Los recursos como css imagenes o librerías (bootstrap,jquery...) se utilizan desde cualquier lado accediendo mediante su ruta desde resources:

resources/libs/bootstrap.min.css

Para incluir directamente estos ficheros en una vista:

<jsp:include page="header.jsp"></jsp:include>

En el fiechero header.jsp se deberían añadir las nuevas librerías, ficheros js i css que se añadan al proyecto.

## CONTROLADORES


La Base de spring, los mètodos pueden devolver ModelAndView o un String con el nombre de la vista, el framework intentará interpretar que es lo que le estamos pidiendo. Por convenio, en este proyecto usaremos un return de ModelAndView. El primer parámetro es el nombre del objeto que usaremos (rellenaremos) en la vista, en caso de que sea un new usaremos "command" , el último paràmetro es el tipo de objeto. Si pasamos una lista, podemos obviar el "command".

 se asignará un RequestMapping para la clase controlador (/trabajador), i un RequestMapping inferior para cada uno de los métodos.

EJ:

@Controller
@RequestMapping("/trabajador")
public class ControllerTrabajador {
    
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
         
    }

## REDIRECCIONES

Siempre se harán peticiones a un controlador, nunca se puede llamar directamente a una vista (spring asegura arquitectura MVC)

Para realizar las peticiones desde las vistas a un controlador, se utilizarà la variable ${base}, asignada en el fichero header.jsp, seguido del RequestMapping completo del controlador.

Por ejemplo, podemos ver un ejemplo en el que se llama al controlador anterior:

<form:form action="${base}/trabajador/insertar.htm" method="POST">

En el caso de mostrar una vista desde el controlador, se puede utilizar sencillamente return new ModelAndView("nombredelavista")


Falta investigar redireccion controlador-controlador.

## VISTAS

Se encuentran en la carpeta Views dentro de WEB-INF. El formato de las vistas siempre serà .jsp

Para enviar variables al controlador, necesitamos que antes se hayan declarado los objetos en la vista.
Para el ejemplo anterior:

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

En este caso y como es un objeto trabajador, spring lo encuentra automàticamente, si hubieran diversos formularios se podria utilizar el atributo form modelAttribute o commandName. Se puede cargar diretamente una lista con el tag <form:options items>

## DAO

Se harán 2 clases DAO por Clase una Interficie abstracta con una lista de los métodos i una case IMPL que implementará esta interfície i sus métodos mediante hibernate.