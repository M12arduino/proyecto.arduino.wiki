Para crear un webService con spring, se utiliza la anotación restController. 
En este ejemplo se crea un Web service que recibe por parámetro un valor código y devuelve un String Json con la información del mismo.

@RestController
public class WebService {
    private ServiceOrdenFabricacion sO = new ServiceOrdenFabricacion();

    @RequestMapping("/ejecutaws")
    public String ordenEnJson(@RequestParam(value="codigo", defaultValue ="OF001") String codigo) {
        OrdenFabricacionArduino ordenFab = new OrdenFabricacionArduino();
        OrdenFabricacion buscaOrd = sO.buscarOrden(codigo);
        ordenFab.setAcciones(buscaOrd.getProceso().getAcciones());
        ordenFab.setCodigo(buscaOrd.getCodigo());
        ordenFab.setProridad(buscaOrd.getProridad());
        ordenFab.setId(buscaOrd.getId());
        ordenFab.setDescripcion(buscaOrd.getDescripcion());
        String response = "No hay nada";
            try {
                ObjectMapper mapperObj = new ObjectMapper();
                response = mapperObj.writeValueAsString(ordenFab);
            } catch (IOException ex) {
                response = ex.getMessage();
            }
        
        
        
        return response;
    }
}

Para más información sobre los REST WebService en spring :  
https://www.genuitec.com/spring-frameworkrestcontroller-vs-controller/