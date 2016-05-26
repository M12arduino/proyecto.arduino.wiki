Siempre se harán peticiones a un controlador, nunca se puede llamar directamente a una vista (spring asegura arquitectura MVC)

Para realizar las peticiones desde las vistas a un controlador, se utilizarà la variable ${base}, asignada en el fichero header.jsp, seguido del RequestMapping completo del controlador.

Por ejemplo, podemos ver un ejemplo en el que se llama al controlador anterior:

En el caso de mostrar una vista desde el controlador, se puede utilizar sencillamente return new ModelAndView("nombredelavista")

