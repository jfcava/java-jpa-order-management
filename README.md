# Sistema de Gestión de Pedidos — JPA / Hibernate & H2

Sistema backend desarrollado en **Java 21** enfocado en administrar el ciclo de vida completo de Productos y Categorías utilizando la especificación **JPA (Jakarta Persistence API)** con **Hibernate** como proveedor ORM y **H2 Database** en modo archivo local.

---

## Características Principales

* **Arquitectura Limpia & Repositorio Genérico:** Implementación de `BaseRepository<T>` abstracto para el manejo genérico de transacciones y operaciones CRUD.
* **Baja Lógica Garantizada:** Ninguna entidad se elimina físicamente de la base de datos; la baja opera cambiando el estado a `eliminado = true` y validando integridad antes de desactivar categorías con productos activos.
* **Relaciones Unidireccionales:** Mapeo `@OneToMany` desde `Categoria` hacia `Producto` administrado directamente en la base de datos.
* **Consultas JPQL Avanzadas:** Proyecciones y consultas tipadas con `JOIN` navegando la colección unidireccional y agrupando resultados en arreglos de datos (`List<Object[]>`).
* **Interfaz de Consola Robusta:** Navegación por menús interactivos, manejo de excepciones defensivo, soporte para campos opcionales e impresiones tabuladas mediante `System.out.printf`.

---

## Tecnologías Utilizadas

* **Lenguaje:** Java 21
* **Persistencia:** JPA 3.1 / Jakarta EE
* **Proveedor ORM:** Hibernate 6.4.4
* **Base de Datos:** H2 Database Engine (modo archivo local: `./data/jpa_db`)
* **Herramientas de Utilidad:** Lombok (`@SuperBuilder`, `@Getter`, `@Setter`)
* **Gestor de Construcción:** Gradle (Kotlin DSL)

---

## Configuración del Entorno de Persistencia

El archivo `persistence.xml` (ubicado en `src/main/resources/META-INF/persistence.xml`) configura la unidad de persistencia `parcial2PU` conectándose a H2 en modo archivo:

```xml
<property name="jakarta.persistence.jdbc.driver" value="org.h2.Driver"/>
<property name="jakarta.persistence.jdbc.url" value="jdbc:h2:file:./data/jpa_db"/>
<property name="jakarta.persistence.jdbc.user" value="sa"/>
<property name="jakarta.persistence.jdbc.password" value=""/>
<property name="hibernate.hbm2ddl.auto" value="update"/>
```

---

## Instrucciones para Ejecutar el Proyecto

1. **Clonar el repositorio:**
   ```bash
   git clone [https://github.com/jfcava/java-jpa-order-management.git](https://github.com/jfcava/java-jpa-order-management.git)
   cd java-jpa-order-management
   ```
2. **Compilar el proyecto:**
   ```bash
   ./gradlew clean build
   ```
3. **Ejecutar desde el IDE:**
   * Abrir el proyecto como proyecto **Gradle** en **IntelliJ IDEA**, **Eclipse** o **VS Code** (con plugin de **Lombok** activo).
   * Ejecutar `src/main/java/com/tp/jpa/Main.java`.

---

## Funcionalidades del Menú Interactivo

1. **Gestionar Categorías:** Alta con validación de campos obligatorios, modificación parcial conservando valores previos al presionar *Enter*, y baja lógica con verificación automática de productos activos asociados.
2. **Gestionar Productos:** Alta asociada a una categoría activa existente (precio mayor a 0, stock mayor o igual a 0) y baja lógica preservando historial.
3. **Reportes:** Ejecución de consulta JPQL con `JOIN` entre `Categoria` y `Producto` para listar productos activos junto al nombre de su categoría.

---

## Autor

**Juan Franco Cavallieri** — [LinkedIn](https://www.linkedin.com/in/juan-franco-cavallieri/) · [GitHub](https://github.com/jfcava)  
*Tecnicatura Universitaria en Programación — Universidad Tecnológica Nacional (UTN)*
