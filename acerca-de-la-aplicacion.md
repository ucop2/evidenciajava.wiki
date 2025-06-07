# Acerca de la aplicación

Esta aplicación simula un sistema de administración de citas médicas. Permite:

- Registrar doctores y pacientes.
- Crear y gestionar citas médicas.
- Asociar cada cita con un doctor y un paciente.
- Controlar el acceso mediante administradores.
- Guardar toda la información en archivos CSV para garantizar portabilidad.

El sistema está diseñado para funcionar como una aplicación Java portable y puede compilarse como un FAT JAR, ejecutable en cualquier sistema operativo con Java instalado.

# Estructura del Proyecto

## 🔁 Diagrama de flujo (entrega uno)

![Diagrama de flujo de gestión de citas](https://github.com/user-attachments/assets/05f88d06-0b8a-4ddf-b330-0b1be9bc3c82)

## 📦 Clases del sistema

### `SistemaCitas`
- **Propósito:** Clase principal. Contiene el menú, controla el flujo del programa.
- **Métodos:**
  - `iniciar()`: Muestra menú y controla autenticación.
  - `altaDoctor()`: Agrega un nuevo doctor.
  - `altaPaciente()`: Agrega un nuevo paciente.
  - `crearCita()`: Crea una cita nueva.

### `Doctor`
- **Atributos:** `id`, `nombre`, `especialidad`.
- **Propósito:** Representa un doctor registrado.

### `Paciente`
- **Atributos:** `id`, `nombre`.
- **Propósito:** Representa un paciente registrado.

### `Cita`
- **Atributos:** `id`, `fechaHora`, `motivo`, `idDoctor`, `idPaciente`.
- **Propósito:** Representa una cita médica.

### `Administrador`
- **Atributos:** `id`, `password`.
- **Método:** `autenticar(id, contraseña)`: Verifica credenciales.
- **Propósito:** Controla el acceso al sistema.

# Guías de uso, compilación y ejecución

## Configuración

1. Instala [Java JDK 17+](https://adoptium.net/).
2. Instala [Apache Maven](https://maven.apache.org/).
3. Clona el repositorio:
   ```bash
   git clone https://github.com/usuario/repositorio.git
   cd repositorio
   ```

## Ejecución en desarrollo

```bash
mvn compile
mvn exec:java -Dexec.mainClass="tu.paquete.SistemaCitas"
```

## Compilar FAT JAR

1. Asegúrate de tener un archivo `pom.xml` con el plugin `maven-assembly-plugin`.
2. Ejecuta:
   ```bash
   mvn clean package
   ```
3. El archivo resultante estará en:
   ```
   target/sistema-citas-1.0-jar-with-dependencies.jar
   ```

## Ejecutar FAT JAR

```bash
java -jar target/sistema-citas-1.0-jar-with-dependencies.jar
```

