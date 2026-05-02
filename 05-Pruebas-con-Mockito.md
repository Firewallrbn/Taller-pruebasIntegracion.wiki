# Pruebas con Mockito

## Estrategia

Mockito permite **simular dependencias externas** para probar la logica del caso de uso de forma aislada, sin necesidad de una base de datos real. En lugar de `RegistryRepository` (H2), se usa un **mock** de `RegistryRepositoryPort`.

## Configuracion del mock

```java
@Before
public void setUp() {
    repo = mock(RegistryRepositoryPort.class);
    registry = new Registry(repo);
}
```

## Operaciones clave de Mockito utilizadas

| Operacion | Proposito | Ejemplo |
|-----------|-----------|---------|
| `when(...).thenReturn(...)` | Define el comportamiento simulado | `when(repo.existsById(7)).thenReturn(true)` |
| `verify(repo).save(...)` | Verifica que se invoco save() | `verify(repo).save(8, "Carlos", 25, true)` |
| `verify(repo, never()).save(...)` | Verifica que NUNCA se invoco save() | `verify(repo, never()).save(anyInt(), anyString(), anyInt(), anyBoolean())` |
| `doThrow(...).when(repo).save(...)` | Simula una excepcion en save() | `doThrow(new SQLException("...")).when(repo).save(...)` |

## Casos de prueba implementados

| # | Test | Configuracion del mock | Assert |
|---|------|----------------------|--------|
| 1 | `shouldReturnDuplicatedWhenRepoSaysExists` | `existsById(7)` → true | Result=DUPLICATED, `verify(repo, never()).save(...)` |
| 2 | `shouldCallSaveWhenPersonDoesNotExist` | `existsById(8)` → false | Result=VALID, `verify(repo).save(8, "Carlos", 25, true)` |
| 3 | `shouldThrowIllegalStateExceptionWhenSaveFails` | `existsById(9)` → false, `save()` → SQLException | `IllegalStateException` lanzada |

## Beneficios de usar mocks vs. H2

| Aspecto | Mock (Mockito) | BD real (H2) |
|---------|---------------|--------------|
| **Velocidad** | Muy rapido (sin IO) | Rapido (BD en memoria) |
| **Configuracion** | Minima | Necesita schema y JDBC URL |
| **Realismo** | Bajo (comportamiento simulado) | Alto (SQL real) |
| **Control de errores** | Facil simular excepciones | Dificil (requiere manipular la BD) |
| **Uso tipico** | Probar logica de negocio aislada | Verificar persistencia real |

## Reto adicional: FakeRepository

Como alternativa a Mockito, se puede crear un `FakeRepository` que guarde datos en una `HashMap` en memoria:

```java
public class FakeRegistryRepository implements RegistryRepositoryPort {
    private final Map<Integer, RegistryRecord> store = new HashMap<>();

    @Override
    public boolean existsById(int id) {
        return store.containsKey(id);
    }

    @Override
    public void save(int id, String name, int age, boolean alive) {
        store.put(id, new RegistryRecord(id, name, age, alive));
    }

    @Override
    public Optional<RegistryRecord> findById(int id) {
        return Optional.ofNullable(store.get(id));
    }
}
```

Este enfoque es util cuando se necesita un doble de prueba mas realista que un mock pero sin la complejidad de una BD real.

## Archivo de pruebas

`RegistryWithMockTest.java` — [ver codigo en el repositorio](https://github.com/juanfwll/TYVS-Taller_Pruebas_Integracion/blob/main/registraduria/src/test/java/edu/unisabana/tyvs/registry/application/usecase/RegistryWithMockTest.java)
