Por convención general se realizan dos clases DAO por entidad. 
Una de estas clases será una interfície abstracta que describirá los métodos que debe tener todos los daos que se añadan en un futuro , un ejemplo de interfície es la siguiente:

public interface DaoRobot {

    public Robot buscarRobot(String codigo);
    
    public Robot buscarRobot(Map<String, Object> whereMap);

    public List<Robot> obtenerListaRobots(Map<String, Object> whereMap);

    public List<Robot> obtenerListaRobots();

    public Robot guardarRobot(Robot rob);

    public Robot actualizarRobot(Robot rob);
    
    public void eliminarRobot(Robot rob);

}

La implementación de dichas interficies, tendrán definidos estos métodos y realizarán las operaciones pertinentes

