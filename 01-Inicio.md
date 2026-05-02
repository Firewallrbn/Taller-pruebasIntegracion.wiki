# Inicio — Taller de Pruebas de Integracion y Sistema

## Dominio y proposito del sistema

El sistema de **Registraduria** es una aplicacion Spring Boot que gestiona el registro de votantes (ciudadanos). Permite registrar una persona para votar validando:

- Que la persona sea **mayor de edad** (>= 18 anios).
- Que la persona este **viva**.
- Que el **ID no sea duplicado**.
- Que el **ID no sea invalido** (<= 0).

La respuesta del sistema indica si el registro fue `VALID`, `DUPLICATED`, `UNDERAGE`, `DEAD` o `INVALID`, acompanado del codigo HTTP correspondiente.

## Miembros del equipo

Ver archivo `integrantes.txt` en la raiz del repositorio.

| Nombre | Correo institucional |
|--------|----------------------|
| [Nombre completo] | [correo@unisabana.edu.co] |

**Curso:** Testing y Validacion de Software  
**Programa:** Maestria en Ingenieria de Software  
**Universidad de La Sabana** — 2025

## Resumen de resultados

| Metrica | Valor |
|---------|-------|
| Tests totales | 20 (9 H2 + 3 Mock + 7 HTTP + 1 unitaria) |
| Tests pasados | 20/20 |
| Cobertura global | 89% |
| Cobertura application | 90% |
| Cobertura delivery | 82% |
| Coleccion Postman | [Ver en Postman](https://www.postman.com/juandavid-4672575/workspace/juan-david/collection/43956930-b372aee3-9745-4594-9f76-093b5e7bfa47) |

## Enlaces rapidos

| # | Pagina | Contenido |
|---|--------|-----------|
| 1 | [Inicio](01-Inicio) | Dominio, proposito y resumen de resultados |
| 2 | [Tipos de Pruebas](02-Tipos-de-Pruebas) | Diferencias entre unitarias, integracion y sistema |
| 3 | [Arquitectura Limpia](03-Arquitectura-Limpia) | Diagrama de capas y enlaces al codigo |
| 4 | [Pruebas de Integracion (H2)](04-Pruebas-de-Integracion) | Casos con base de datos en memoria |
| 5 | [Pruebas con Mockito](05-Pruebas-con-Mockito) | Casos con repositorio simulado |
| 6 | [Pruebas de Sistema (HTTP)](06-Pruebas-de-Sistema) | Casos end-to-end con evidencias |
| 7 | [Resultados](07-Resultados) | Reporte JaCoCo y analisis de cobertura |
| 8 | [Matriz de Pruebas](08-Matriz-de-Pruebas) | Tabla completa de casos |
| 9 | [Conclusiones](09-Conclusiones) | Reflexion tecnica final |
