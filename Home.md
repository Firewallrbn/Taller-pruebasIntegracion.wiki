# 🗳️ Registraduría — Taller de Pruebas de Integración y Sistema

> Implementación de **pruebas de integración** (H2 + Mockito) y **pruebas de sistema** (HTTP) sobre una **Arquitectura Limpia** con Spring Boot.

---

## 👤 Integrantes

| Nombre | Programa |
|---|---|
| Juan David Cruz Ángel | Ingeniería de Software |

**Universidad:** Universidad de La Sabana  
**Curso:** Testing y Validación de Software  
**Año:** 2026

---

## 🎯 ¿Qué hace este proyecto?

El sistema valida si una persona puede registrarse como votante en la Registraduría. El endpoint `POST /register` procesa la solicitud a través de **4 capas** y aplica las reglas de negocio:

```
HTTP Request ──► Controller ──► Registry ──► Repository (H2)
     │                │             │              │
     │                │             │              └─ persistencia real
     │                │             └─ 5 reglas de negocio
     │                └─ @Valid + @ExceptionHandler
     └─ JSON con datos de la persona
```

---

## 📊 Resumen de resultados

| Métrica | Valor |
|---------|-------|
| Tests totales | 20 (9 H2 + 3 Mock + 7 HTTP + 1 unitaria) |
| Tests pasados | 20/20 ✅ |
| Cobertura global | **89%** |
| Cobertura application | **90%** |
| Cobertura delivery | **82%** |
| Colección Postman | [Ver en Postman](https://www.postman.com/juandavid-4672575/workspace/juan-david/collection/43956930-b372aee3-9745-4594-9f76-093b5e7bfa47) |

---

## 📖 Navegación

| # | Página | Contenido |
|---|--------|-----------|
| 1 | [Tipos de Pruebas](Tipos-de-Pruebas) | Unitarias vs Integración vs Sistema |
| 2 | [Arquitectura Limpia](Arquitectura-Limpia) | Diagrama de capas + enlaces al código |
| 3 | [Pruebas de Integración](Pruebas-de-Integracion) | H2 + patrón AAA + 9 casos |
| 4 | [Pruebas con Mockito](Pruebas-con-Mockito) | when/verify/never + FakeRepository |
| 5 | [Pruebas de Sistema](Pruebas-de-Sistema) | HTTP + @Valid + evidencias visuales |
| 6 | [Resultados](Resultados) | JaCoCo 89% + Newman 7/7 |
| 7 | [Matriz de Pruebas](Matriz-de-Pruebas) | 16 casos probados en tabla |
| 8 | [Conclusiones](Conclusiones) | Reflexión técnica final |

---

## 🚀 Ejecutar

```bash
cd registraduria
mvn clean verify
```

**Resultado esperado:** 20 tests, 0 fallos, BUILD SUCCESS.

---

## 📋 Checklist de entrega

- [x] Proyecto compila con `mvn clean verify` sin errores
- [x] `.gitignore` configurado
- [x] `integrantes.txt` con nombres y correos
- [x] 9 pruebas de integración con H2 (≥ 3 requeridas)
- [x] 3 pruebas con Mockito (≥ 2 requeridas)
- [x] 7 pruebas de sistema HTTP (≥ 2 requeridas)
- [x] Patrón AAA en todas las pruebas
- [x] Validaciones @Valid en PersonDTO
- [x] Cobertura JaCoCo: **89% global**, **90% application**, **82% delivery**
- [x] `defectos.md` con 6 defectos documentados
- [x] Wiki completa con 8 secciones
- [x] Matriz de pruebas con 16 casos
- [x] Colección Postman ejecutada con Newman (7/7 passed)
- [x] Evidencias visuales de todas las pruebas HTTP
- [x] Código sin duplicación, constantes extraídas, buen nombrado
