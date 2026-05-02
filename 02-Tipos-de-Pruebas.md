# Tipos de Pruebas

## Diferencias entre pruebas unitarias, de integracion y de sistema

| Tipo de prueba | Que verifica | Alcance | Herramientas |
|----------------|-------------|---------|--------------|
| **Unitaria** | Una clase o metodo de forma aislada | Clase individual | JUnit |
| **Integracion** | Interaccion entre modulos o capas | Varias clases/capas | JUnit + H2 |
| **Integracion (Mock)** | Interaccion con dependencia simulada | Caso de uso + mock | JUnit + Mockito |
| **Sistema (HTTP)** | Comportamiento extremo a extremo via API | Servidor completo | TestRestTemplate, MockMvc |

### Pruebas unitarias
- Verifican el comportamiento de **una clase** de forma aislada.
- Las dependencias se simulan con **mocks** o **stubs**.
- **Ejemplo:** probar que `Registry.registerVoter()` retorna `UNDERAGE` cuando la edad es menor a 18.

### Pruebas de integracion
- Verifican que los modulos **interactuen correctamente**.
- Usan una **base de datos real** (H2 en memoria) para validar persistencia.
- **Ejemplo:** probar que al registrar una persona, `RegistryRepository.save()` efectivamente persiste el dato en H2 y `existsById()` lo confirma.

### Pruebas de sistema
- Verifican el sistema como **caja negra** desde su interfaz publica (API REST).
- No dependen de la implementacion interna.
- **Ejemplo:** hacer `POST /register` con un JSON y validar el codigo HTTP y el body de respuesta.

## Archivos relacionados

| Tipo | Archivo | Codigo |
|------|---------|--------|
| Unitaria | `RegistryWithMockTest.java` | [ver](../registraduria/src/test/java/edu/unisabana/tyvs/registry/application/usecase/RegistryWithMockTest.java) |
| Integracion (H2) | `RegistryTest.java` | [ver](../registraduria/src/test/java/edu/unisabana/tyvs/registry/application/usecase/RegistryTest.java) |
| Sistema (HTTP) | `RegistryControllerIT.java` | [ver](../registraduria/src/test/java/edu/unisabana/tyvs/registry/delivery/rest/RegistryControllerIT.java) |
