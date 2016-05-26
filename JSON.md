Para poder trabajar con JSON en java, se necesita la librería jackson, que se puede encontrar en el siguiente respositorio:  https://github.com/codehaus/jackson.

Una vez que la librería se ha añadido correctamente, se puede trabajar con JSON, para ello jackson utilizará los getters y los setters de nuestras classes para tratar de adivinar como construïr el objeto, por eso es importante que el nombre de éstos coincida con el nombre de los atributos en el objeto JSON.

Primeramente hay que declarar un objeto

Para transformar un String json a clase java se utiliza la siguiente sentencia:

User user = mapper.readValue(jsonInString, User.class);