# Conclusiones Tecnicas

## Reflexion final

### 1. Que capas fueron mas dificiles de probar y por que?

La capa **delivery (REST)** fue la mas desafiante porque:
- Requiere levantar el contexto completo de Spring Boot para las pruebas HTTP con `TestRestTemplate`.
- Las validaciones con `@Valid` requieren configuracion adicional de dependencias (`spring-boot-starter-validation`).
- El manejo de excepciones (`MethodArgumentNotValidException`, `IllegalArgumentException`) necesita `@ExceptionHandler` en el controlador para retornar codigos HTTP adecuados en lugar de 500 genericos.

En contraste, la capa **application** fue la mas facil de probar gracias a la inversion de dependencias (puerto `RegistryRepositoryPort`), que permite intercambiar entre H2 real y Mockito sin cambiar el codigo del caso de uso.

### 2. Que beneficios observas en usar mocks frente a H2 o base real?

| Mockito | H2 | Base real (PostgreSQL, MySQL) |
|---------|-----|------|
| **Velocidad:** milisegundos | Rapido | Lento (conexion de red) |
| **Aislamiento:** total (sin side effects) | Bueno (BD en memoria) | Pobre (datos compartidos) |
| **Control:** simulacion exacta de condiciones (excepciones, valores de retorno) | Limitado | Muy limitado |
| **Verificacion:** `verify()` confirma interacciones esperadas | Solo via queries | Solo via queries |

Los mocks son ideales para **probar logica de negocio aislada** y **simular fallos** (ej: `SQLException`). H2 es ideal para **validar persistencia real** con SQL, y la base real solo se usa en entornos de staging/QA.

### 3. Como mejorarias el disenio de RegistryController o RegistryRepository para facilitar las pruebas automaticas?

- **RegistryController:** Separar la logica de mapeo DTO→Person en un mapper dedicado facilitaria probar esa conversion de forma unitaria. Actualmente esta acoplada al metodo `register()`.

- **RegistryRepository:** En lugar de recibir la URL JDBC como String en el constructor, se podria usar `DataSource` de Spring (inyectado), lo que permitiria configurar H2, PostgreSQL, etc. sin cambiar codigo, solo configuracion. Esto mejoraria la testabilidad usando `@DataJpaTest` o similar.

- Agregar un **manejador global de excepciones** (`@ControllerAdvice`) en lugar de `@ExceptionHandler` en cada controlador haria el codigo mas mantenible y las pruebas mas predecibles.

### 4. Que aprendiste sobre integracion continua (CI) al ejecutar tus pruebas con Maven y JaCoCo?

- **`mvn verify`** ejecuta pruebas unitarias (Surefire) + integracion (Failsafe) y genera reporte JaCoCo en un solo comando. Esto es la base para cualquier pipeline CI.
- **JaCoCo** proporciona metricas cuantitativas (cobertura por linea, rama, metodo) que ayudan a identificar codigo no probado. Sin embargo, la cobertura no garantiza calidad: pruebas mal diseniadas pueden dar 100% de cobertura sin validar comportamientos reales.
- La separacion de tests (`*Test.java` → Surefire, `*IT.java` → Failsafe) permite ejecutar pruebas rapidas en cada commit y pruebas mas lentas solo antes del merge.
- Configurar un pipeline en GitHub Actions que ejecute `mvn verify` en cada push y rechace merges si falla es una practica fundamental de CI/CD que asegura que el codigo siempre este en estado desplegable.

### 5. Lecciones aprendidas

- La arquitectura limpia **facilita significativamente** las pruebas al desacoplar capas mediante puertos e interfaces.
- El patron **AAA (Arrange-Act-Assert)** mantiene las pruebas legibles, estructuradas y faciles de mantener.
- Combinar **H2 + Mockito + TestRestTemplate** cubre diferentes niveles de la piramide de pruebas: integracion, unidad con dobles, y extremo a extremo.
- Las **validaciones con `@Valid`** son una forma declarativa y potente de asegurar la integridad de los datos antes de que lleguen al dominio.
- Documentar defectos en `defectos.md` ayuda a rastrear problemas encontrados durante las pruebas y su estado de resolucion.

## Codigo relacionado

| Archivo | Codigo |
|---------|--------|
| `Registry.java` (caso de uso) | [ver](../registraduria/src/main/java/edu/unisabana/tyvs/registry/application/usecase/Registry.java) |
| `RegistryController.java` (endpoint) | [ver](../registraduria/src/main/java/edu/unisabana/tyvs/registry/delivery/rest/RegistryController.java) |
| `RegistryRepository.java` (persistencia) | [ver](../registraduria/src/main/java/edu/unisabana/tyvs/registry/infrastructure/persistence/RegistryRepository.java) |
| `PersonDTO.java` (validaciones) | [ver](../registraduria/src/main/java/edu/unisabana/tyvs/registry/domain/model/rq/PersonDTO.java) |
