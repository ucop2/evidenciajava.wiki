Welcome to the evidenciajava wiki!

Contenido:

Esta aplicación simula un sistema de administración de citas médicas. Permite:

Registrar doctores y pacientes.

Crear y gestionar citas médicas.

Asociar cada cita con un doctor y un paciente.

Controlar el acceso mediante administradores.

Guardar toda la información en archivos CSV para garantizar portabilidad.

El sistema está diseñado para funcionar como una aplicación Java portable y puede compilarse como un FAT JAR, ejecutable en cualquier sistema operativo con Java instalado.


SistemaCitas
Propósito: Clase principal. Contiene el menú, controla el flujo del programa.

Métodos:

iniciar(): Muestra menú y controla autenticación.

altaDoctor(): Agrega un nuevo doctor.

altaPaciente(): Agrega un nuevo paciente.

crearCita(): Crea una cita nueva.

Doctor
Atributos: id, nombre, especialidad.

Propósito: Representa un doctor registrado.

Paciente
Atributos: id, nombre.

Propósito: Representa un paciente registrado.

Cita
Atributos: id, fechaHora, motivo, idDoctor, idPaciente.

Propósito: Representa una cita médica.

Administrador
Atributos: id, password.

Método: autenticar(id, contraseña): Verifica credenciales.

Propósito: Controla el acceso al sistema.

Configuración
Instala [Java JDK 17+](https://adoptium.net/).

Instala [Apache Maven](https://maven.apache.org/).

Clona el repositorio:

bash
Copiar
Editar
git clone https://github.com/usuario/repositorio.git
cd repositorio

Ejecución en desarrollo
bash
Copiar
Editar
mvn compile
mvn exec:java -Dexec.mainClass="tu.paquete.SistemaCitas"

Compilar FAT JAR
Asegúrate de tener un archivo pom.xml con el plugin maven-assembly-plugin.

Ejecuta:

bash
Copiar
Editar
mvn clean package
El archivo resultante estará en:

bash
Copiar
Editar
target/sistema-citas-1.0-jar-with-dependencies.jar

Ejecutar FAT JAR
bash
Copiar
Editar
java -jar target/sistema-citas-1.0-jar-with-dependencies.jar
