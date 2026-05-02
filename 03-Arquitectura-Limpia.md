# Arquitectura Limpia

## Diagrama de capas

```
  ┌───────────────────────────────────────┐
  │           DELIVERY (REST)             │
  │   RegistryController.java             │
  │   PersonDTO (request body)            │
  └───────────────┬───────────────────────┘
                  │ usa
  ┌───────────────▼───────────────────────┐
  │           APPLICATION                 │
  │   Registry.java (caso de uso)         │
  │   RegistryRepositoryPort (puerto)     │
  └───────┬───────────────────┬───────────┘
          │ usa               │ implementa
  ┌───────▼───────┐   ┌───────▼───────────┐
  │   DOMAIN      │   │ INFRASTRUCTURE    │
  │   Person      │   │ RegistryRepository│
  │   Gender      │   │ RegistryRecord    │
  │   RegisterResult│  │ (JDBC + H2)      │
  └───────────────┘   └───────────────────┘
```

## Descripcion de cada capa

### `domain`

Contiene las **reglas de negocio** puras. No depende de frameworks externos.

| Archivo | Funcion | Codigo |
|---------|---------|--------|
| `Person.java` | Modelo de persona con nombre, ID, edad, genero y estado vital | [ver](../registraduria/src/main/java/edu/unisabana/tyvs/registry/domain/model/Person.java) |
| `Gender.java` | Enum con valores `MALE` y `FEMALE` | [ver](../registraduria/src/main/java/edu/unisabana/tyvs/registry/domain/model/Gender.java) |
| `RegisterResult.java` | Enum con resultados: `VALID`, `DUPLICATED`, `UNDERAGE`, `DEAD`, `INVALID` | [ver](../registraduria/src/main/java/edu/unisabana/tyvs/registry/domain/model/RegisterResult.java) |

### `application`

Coordina los **casos de uso**. Define puertos (interfaces) para desacoplar la infraestructura.

| Archivo | Funcion | Codigo |
|---------|---------|--------|
| `Registry.java` | Caso de uso principal: valida y registra votantes | [ver](../registraduria/src/main/java/edu/unisabana/tyvs/registry/application/usecase/Registry.java) |
| `RegistryRepositoryPort.java` | Interfaz puerto de salida para persistencia | [ver](../registraduria/src/main/java/edu/unisabana/tyvs/registry/application/port/out/RegistryRepositoryPort.java) |

### `infrastructure`

Implementa los puertos con tecnologia concreta (JDBC + H2).

| Archivo | Funcion | Codigo |
|---------|---------|--------|
| `RegistryRepository.java` | Implementacion JDBC del repositorio con H2 en memoria | [ver](../registraduria/src/main/java/edu/unisabana/tyvs/registry/infrastructure/persistence/RegistryRepository.java) |
| `RegistryRecord.java` | Record que representa una fila en la tabla `voters` | [ver](../registraduria/src/main/java/edu/unisabana/tyvs/registry/infrastructure/persistence/RegistryRecord.java) |

### `delivery`

Expone el sistema al exterior via REST API.

| Archivo | Funcion | Codigo |
|---------|---------|--------|
| `RegistryController.java` | Controlador REST con `POST /register`, validaciones `@Valid` y manejo de excepciones | [ver](../registraduria/src/main/java/edu/unisabana/tyvs/registry/delivery/rest/RegistryController.java) |
| `PersonDTO.java` | Objeto de transferencia con anotaciones de Bean Validation | [ver](../registraduria/src/main/java/edu/unisabana/tyvs/registry/domain/model/rq/PersonDTO.java) |

### `config`

| Archivo | Funcion | Codigo |
|---------|---------|--------|
| `RegistryConfig.java` | Configuracion de beans de Spring para el repositorio y caso de uso | [ver](../registraduria/src/main/java/edu/unisabana/tyvs/registry/config/RegistryConfig.java) |

## Beneficios para pruebas

La arquitectura limpia permite:

- **Probar el dominio sin framework** (pruebas unitarias puras).
- **Simular el repositorio con Mockito** sin tocar la BD (pruebas con mocks).
- **Usar H2 real** en los tests de integracion reemplazando una BD externa.
- **Probar el sistema completo via HTTP** con `TestRestTemplate` (pruebas de sistema).
