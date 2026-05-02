# Pruebas de Integracion (H2)

## Estrategia

Las pruebas de integracion con H2 validan la interaccion real entre el caso de uso `Registry` y el repositorio `RegistryRepository`. Se utiliza una base de datos **H2 en memoria** (`jdbc:h2:mem:regdb;DB_CLOSE_DELAY=-1`) para garantizar:

- **Aislamiento:** cada test tiene su propia BD.
- **Velocidad:** no requiere instalacion externa.
- **Realismo:** se ejecutan sentencias SQL reales (INSERT, SELECT).

## Flujo de prueba

1. **Arrange:** se crea la tabla (`initSchema`), se limpian datos (`deleteAll`), se instancia el repositorio y el caso de uso.
2. **Act:** se invoca `registry.registerVoter(person)`.
3. **Assert:** se verifica el `RegisterResult` y se valida la persistencia con `repo.existsById(id)`.

## Formato AAA (Arrange – Act – Assert)

Todas las pruebas siguen el patron AAA:

```java
// Arrange
Person p = new Person("Ana", 100, 30, Gender.FEMALE, true);

// Act
RegisterResult result = registry.registerVoter(p);

// Assert
assertEquals(RegisterResult.VALID, result);
assertTrue(repo.existsById(100));
```

## Casos de prueba implementados

| # | Test | Escenario | Clase de equivalencia | Resultado |
|---|------|-----------|----------------------|-----------|
| 1 | `shouldRegisterValidPerson` | ID=100, age=30, alive=true, female | Valida | VALID |
| 2 | `shouldPersistValidVoterAndRejectDuplicates` | Segundo registro con mismo ID=100 | Duplicado | Primer: VALID, Segundo: DUPLICATED |
| 3 | `shouldReturnUnderageWhenPersonIsLessThan18` | age=16 | Menor de edad | UNDERAGE |
| 4 | `shouldReturnDeadWhenPersonIsNotAlive` | alive=false | Fallecido | DEAD |
| 5 | `shouldReturnInvalidWhenIdIsZeroOrNegative` | id=0, id=-1 | ID invalido | INVALID |
| 6 | `shouldReturnInvalidWhenPersonIsNull` | person=null | Nulo | INVALID |
| 7 | `shouldFindSavedPersonById` | ID=500 registrado | Persistencia | RegistryRecord encontrado |
| 8 | `shouldReturnEmptyWhenPersonNotFound` | ID=999 no existe | No encontrado | Optional.empty() |
| 9 | `shouldUseFullConstructorForRepository` | Constructor con user/password | Configuracion | Registro exitoso |

## Evidencia de persistencia

Cada test con H2 verifica que los datos se persisten (o no) realmente en la base de datos:

- `repo.existsById(id)` → confirma si el registro quedo guardado.
- `repo.findById(id)` → recupera el registro completo con todos sus campos.
- Para casos de error (UNDERAGE, DEAD, INVALID), se verifica que **NO** se persistio nada.

## Reto adicional: Simular error de conexion

Se puede simular un error de conexion H2 usando una URL JDBC invalida:

```java
String badJdbc = "jdbc:h2:mem:regdb_broken;DB_CLOSE_DELAY=-1";
RegistryRepository badRepo = new RegistryRepository(badJdbc);
// Al intentar initSchema() sin crear la tabla correctamente,
// las operaciones fallan con SQLException
```

El caso de uso `Registry` envuelve la excepcion en un `IllegalStateException`, lo cual se valida en la prueba con mock `shouldThrowIllegalStateExceptionWhenSaveFails`.

## Archivo de pruebas

`RegistryTest.java` — [ver codigo en el repositorio](https://github.com/juanfwll/TYVS-Taller_Pruebas_Integracion/blob/main/registraduria/src/test/java/edu/unisabana/tyvs/registry/application/usecase/RegistryTest.java)
