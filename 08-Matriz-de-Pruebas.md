# Matriz de Pruebas

## Tabla resumen de casos probados

| Caso | Entrada | Resultado Esperado | Tipo | Test que lo valida |
|------|----------|--------------------|------|------|
| Persona valida | ID=100, age=30, alive=true, FEMALE | `VALID` | H2 | `RegistryTest.shouldRegisterValidPerson` |
| Persona duplicada | ID=100 registrado 2 veces | Primer: `VALID`, Segundo: `DUPLICATED` | H2 | `RegistryTest.shouldPersistValidVoterAndRejectDuplicates` |
| Menor de edad | ID=200, age=16 | `UNDERAGE` | H2 | `RegistryTest.shouldReturnUnderageWhenPersonIsLessThan18` |
| Persona fallecida | ID=300, alive=false | `DEAD` | H2 | `RegistryTest.shouldReturnDeadWhenPersonIsNotAlive` |
| ID invalido (cero) | ID=0, age=30 | `INVALID` | H2 | `RegistryTest.shouldReturnInvalidWhenIdIsZeroOrNegative` |
| ID invalido (negativo) | ID=-1, age=30 | `INVALID` | H2 | `RegistryTest.shouldReturnInvalidWhenIdIsZeroOrNegative` |
| Duplicado (mock) | existsById(7)→true | `DUPLICATED`, nunca save() | Mock | `RegistryWithMockTest.shouldReturnDuplicatedWhenRepoSaysExists` |
| Save invocado (mock) | existsById(8)→false | `VALID`, save() llamado | Mock | `RegistryWithMockTest.shouldCallSaveWhenPersonDoesNotExist` |
| Excepcion SQL (mock) | save()→SQLException | `IllegalStateException` | Mock | `RegistryWithMockTest.shouldThrowIllegalStateExceptionWhenSaveFails` |
| Registro valido HTTP | `{"name":"Ana","id":100,"age":30,"gender":"FEMALE","alive":true}` | 200 OK / `VALID` | HTTP | `RegistryControllerIT.shouldRegisterValidPerson` |
| Duplicado HTTP | Mismo ID 200 dos veces | 409 CONFLICT / `DUPLICATED` | HTTP | `RegistryControllerIT.shouldReturn409WhenDuplicatedPerson` |
| Menor de edad HTTP | `{"name":"Juan","id":300,"age":16,"gender":"MALE","alive":true}` | 422 / `UNDERAGE` | HTTP | `RegistryControllerIT.shouldReturn422WhenPersonIsUnderage` |
| Fallecido HTTP | `{"name":"Maria","id":400,"age":45,"gender":"FEMALE","alive":false}` | 422 / `DEAD` | HTTP | `RegistryControllerIT.shouldReturn422WhenPersonIsDead` |
| ID invalido HTTP | `{"name":"Luis","id":0,"age":30,"gender":"MALE","alive":true}` | 400 / `INVALID` | HTTP | `RegistryControllerIT.shouldReturn400WhenIdIsInvalid` |
| JSON incompleto HTTP | `{"name":"Ana"}` | 400 BAD REQUEST | HTTP | `RegistryControllerIT.shouldReturn400WhenJsonMissingFields` |
| Genero invalido HTTP | `gender="OTHER"` | 400 / `INVALID_GENDER` | HTTP | `RegistryControllerIT.shouldReturn400WhenGenderIsInvalid` |

**Total:** 16 casos de prueba (5 H2 + 3 Mock + 7 HTTP + 1 unitaria dummy)

## Archivos de pruebas

| Archivo | Casos | Codigo |
|---------|-------|--------|
| `RegistryTest.java` | 9 | [ver](../registraduria/src/test/java/edu/unisabana/tyvs/registry/application/usecase/RegistryTest.java) |
| `RegistryWithMockTest.java` | 3 | [ver](../registraduria/src/test/java/edu/unisabana/tyvs/registry/application/usecase/RegistryWithMockTest.java) |
| `RegistryControllerIT.java` | 7 | [ver](../registraduria/src/test/java/edu/unisabana/tyvs/registry/delivery/rest/RegistryControllerIT.java) |
