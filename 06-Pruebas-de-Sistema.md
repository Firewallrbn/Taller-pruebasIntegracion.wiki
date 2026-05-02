# Pruebas de Sistema (HTTP)

## Estrategia

Las pruebas de sistema validan el **comportamiento completo del sistema** a traves de su API REST (`POST /register`), tratando la aplicacion como una **caja negra**. Se utiliza `TestRestTemplate` de Spring Boot para simular peticiones HTTP reales y `Newman` (CLI de Postman) para ejecutar la coleccion completa.

## Escenarios probados

| # | Test | JSON de entrada | HTTP esperado | Body |
|---|------|----------------|---------------|------|
| 1 | `shouldRegisterValidPerson` | `{"name":"Ana","id":100,"age":30,"gender":"FEMALE","alive":true}` | 200 OK | VALID |
| 2 | `shouldReturn409WhenDuplicatedPerson` | Mismo ID 200 registrado 2 veces | 409 CONFLICT | DUPLICATED |
| 3 | `shouldReturn422WhenPersonIsUnderage` | `{"name":"Juan","id":300,"age":16,"gender":"MALE","alive":true}` | 422 UNPROCESSABLE | UNDERAGE |
| 4 | `shouldReturn422WhenPersonIsDead` | `{"name":"Maria","id":400,"age":45,"gender":"FEMALE","alive":false}` | 422 UNPROCESSABLE | DEAD |
| 5 | `shouldReturn400WhenIdIsInvalid` | `{"name":"Luis","id":0,"age":30,"gender":"MALE","alive":true}` | 400 BAD REQUEST | mensaje de validacion |
| 6 | `shouldReturn400WhenGenderIsInvalid` | `{"name":"Laura","id":500,"age":20,"gender":"OTHER","alive":true}` | 400 BAD REQUEST | INVALID_GENDER |
| 7 | `shouldReturn400WhenJsonMissingFields` | `{"name":"Ana"}` | 400 BAD REQUEST | mensaje de validacion |

## Validaciones con @Valid

Se agregaron anotaciones de validacion en `PersonDTO`:

```java
@NotBlank(message = "name is required")
private String name;

@Min(value = 1, message = "id must be greater than 0")
private int id;

@Min(value = 0, message = "age must be non-negative")
private int age;

@NotBlank(message = "gender is required")
private String gender;
```

Cuando la validacion falla, el controlador captura `MethodArgumentNotValidException` y retorna 400 con un mensaje descriptivo. El controlador tambien maneja `IllegalArgumentException` para generos invalidos.

## Evidencias de ejecucion

### 1. Registro valido — 200 OK

```json
POST http://localhost:8080/register
{
  "name": "Ana",
  "id": 100,
  "age": 30,
  "gender": "FEMALE",
  "alive": true
}
```

![200 OK - VALID](evidencia-200-valid.png)

### 2. Persona duplicada — 409 CONFLICT

```json
POST http://localhost:8080/register
{
  "name": "Pedro",
  "id": 100,
  "age": 25,
  "gender": "MALE",
  "alive": true
}
```

![409 CONFLICT - DUPLICATED](evidencia-409-duplicated.png)

### 3. Menor de edad — 422 UNPROCESSABLE

```json
POST http://localhost:8080/register
{
  "name": "Juan",
  "id": 300,
  "age": 16,
  "gender": "MALE",
  "alive": true
}
```

![422 UNPROCESSABLE - UNDERAGE](evidencia-422-underage.png)

### 4. Persona fallecida — 422 UNPROCESSABLE

```json
POST http://localhost:8080/register
{
  "name": "Maria",
  "id": 400,
  "age": 45,
  "gender": "FEMALE",
  "alive": false
}
```

![422 UNPROCESSABLE - DEAD](evidencia-422-dead.png)

### 5. ID invalido — 400 BAD REQUEST

```json
POST http://localhost:8080/register
{
  "name": "Luis",
  "id": 0,
  "age": 30,
  "gender": "MALE",
  "alive": true
}
```

![400 BAD REQUEST - ID invalido](evidencia-400-invalid-id.png)

### 6. Genero invalido — 400 BAD REQUEST

```json
POST http://localhost:8080/register
{
  "name": "Laura",
  "id": 500,
  "age": 20,
  "gender": "OTHER",
  "alive": true
}
```

![400 BAD REQUEST - Genero invalido](evidencia-400-invalid-gender.png)

### 7. Campos faltantes — 400 BAD REQUEST

```json
POST http://localhost:8080/register
{
  "name": "Ana"
}
```

![400 BAD REQUEST - Campos faltantes](evidencia-400-missing-fields.png)

## Ejecucion con Newman

La coleccion completa se ejecuto con Newman (CLI de Postman):

```bash
npx newman run registraduria-collection.json
```

Resultado: **7 requests, 14 assertions, 0 fallos**.

## Coleccion Postman

- **URL:** [Ver coleccion en Postman](https://www.postman.com/juandavid-4672575/workspace/juan-david/collection/43956930-b372aee3-9745-4594-9f76-093b5e7bfa47)
- **Archivo JSON:** `registraduria-collection.json` en la raiz del repositorio

## Archivos relacionados

- [RegistryController.java](https://github.com/juanfwll/TYVS-Taller_Pruebas_Integracion/blob/main/registraduria/src/main/java/edu/unisabana/tyvs/registry/delivery/rest/RegistryController.java)
- [PersonDTO.java](https://github.com/juanfwll/TYVS-Taller_Pruebas_Integracion/blob/main/registraduria/src/main/java/edu/unisabana/tyvs/registry/domain/model/rq/PersonDTO.java)
- [RegistryControllerIT.java](https://github.com/juanfwll/TYVS-Taller_Pruebas_Integracion/blob/main/registraduria/src/test/java/edu/unisabana/tyvs/registry/delivery/rest/RegistryControllerIT.java)
