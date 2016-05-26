Para poder trabajar con JSON en java, se necesita la librería jackson, que se puede encontrar en el siguiente respositorio:  https://github.com/codehaus/jackson.

Una vez que la librería se ha añadido correctamente, se puede trabajar con JSON, para ello jackson utilizará los getters y los setters de nuestras classes para tratar de adivinar como construïr el objeto, por eso es importante que el nombre de éstos coincida con el nombre de los atributos en el objeto JSON.

Primeramente hay que declarar un objeto ObjectMapper (incluïdo en la libreria jackson) de la siguiente manera:

ObjectMapper mapper = new ObjectMapper();

Para transformar un String json a clase java se utiliza la siguiente sentencia:

User user = mapper.readValue(jsonInString, User.class);

Para transformar una clase java a un string JSON se utiliza la siguiente sentencia:

Usuario user = new Usuario();
String jsonInString = mapper.writeValueAsString(user);

Ambas sentencias deben situarse siempre dentro de un bloque try-catch. Así mismo, hay que tener cuidado al tener relaciones(sobre todo en las relaciones bidireccionales) ya que puede crearse una recursividad que haría lanzar una excepción. El mismo cuidado debe tenerse al aplicar métodos que empiezen por la palabra get, ya que jackson lo interpreta como getter y puede enviar datos que hagan que el JSON no se parsee correctamente. Para evitar ambos casos, se utiliza la anotación @JsonIgnore encima de esos atributos o métodos que no queremos que jackson tenga en cuenta:

  @Override
    public List<String> getFields() {
        return new ArrayList(Arrays.asList("ID", "Nif", "Nombre", "Movil", "Categoria", "Equipo"));
    }

@JsonIgnore
@OneToMany(cascade = CascadeType.PERSIST, fetch = FetchType.EAGER, mappedBy = "robot")
private Set<OrdenFabricacion> ordenes;



