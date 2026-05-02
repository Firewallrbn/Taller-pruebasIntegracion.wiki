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

| Archivo | Funcion |
|---------|--------|
| `Person.java` | Modelo de persona con nombre, ID, edad, genero y estado vital |
| `Gender.java` | Enum con valores `MALE` y `FEMALE` |
| `RegisterResult.java` | Enum con resultados: `VALID`, `DUPLICATED`, `UNDERAGE`, `DEAD`, `INVALID` |

### `application`

Coordina los **casos de uso**. Define puertos (interfaces) para desacoplar la infraestructura.

| Archivo | Funcion |
|---------|--------|
| `Registry.java` | Caso de uso principal: valida y registra votantes |
| `RegistryRepositoryPort.java` | Interfaz puerto de salida para persistencia |

### `infrastructure`

Implementa los puertos con tecnologia concreta (JDBC + H2).

| Archivo | Funcion |
|---------|--------|
| `RegistryRepository.java` | Implementacion JDBC del repositorio con H2 en memoria |
| `RegistryRecord.java` | Record que representa una fila en la tabla `voters` |

### `delivery`

Expone el sistema al exterior via REST API.

| Archivo | Funcion |
|---------|--------|
| `RegistryController.java` | Controlador REST con `POST /register`, validaciones `@Valid` y manejo de excepciones |
| `PersonDTO.java` | Objeto de transferencia con anotaciones de Bean Validation |

### `config`

| Archivo | Funcion |
|---------|--------|
| `RegistryConfig.java` | Configuracion de beans de Spring para el repositorio y caso de uso |

## Beneficios para pruebas

La arquitectura limpia permite:

- **Probar el dominio sin framework** (pruebas unitarias puras).
- **Simular el repositorio con Mockito** sin tocar la BD (pruebas con mocks).
- **Usar H2 real** en los tests de integracion reemplazando una BD externa.
- **Probar el sistema completo via HTTP** con `TestRestTemplate` (pruebas de sistema).
