# Resultados

## Reporte JaCoCo

El reporte de cobertura se genera automaticamente al ejecutar:

```bash
mvn clean verify
```

El reporte HTML se encuentra en: `registraduria/target/site/jacoco/index.html`

### Objetivos de cobertura

| Metrica | Objetivo | Resultado | Estado |
|---------|----------|-----------|--------|
| Cobertura global | >= 80% | **89%** | Cumplido |
| Paquete `application` | >= 70% | **90%** | Cumplido |
| Paquete `delivery` | >= 70% | **82%** | Cumplido |

![Reporte JaCoCo - 89% cobertura global](evidencia-jacoco-cobertura.png)

### Analisis de clases no cubiertas

| Clase | Cobertura | Razon |
|-------|-----------|-------|
| `RegistryApplication.java` | Baja | Solo contiene el metodo `main()`, no se prueba directamente |
| `RegistryConfig.java` | 100% | Beans configurados y utilizados por los tests de integracion |
| `RegistryRecord.java` | Parcial | Solo se usa en consultas `findById()` que no son probadas en todos los tests |
| `PersonDTO.java` | 67% | Getters/setters generados por Lombok; los setters no se invocan directamente |

### Distribucion por paquete

| Paquete | Instrucciones | Ramas |
|---------|--------------|-------|
| `domain.model` | 96% | n/a |
| `domain.model.rq` | 67% | n/a |
| `application.usecase` | 90% | 100% |
| `infrastructure.persistence` | 97% | 62% |
| `delivery.rest` | 82% | 75% |
| `config` | 100% | n/a |

## Resultados de pruebas

### Pruebas unitarias e integracion (Surefire)

| Clase | Tests | Fallos | Errores |
|-------|-------|--------|---------|
| `RegistryTest` | 9 | 0 | 0 |
| `RegistryWithMockTest` | 3 | 0 | 0 |
| `AppTest` | 1 | 0 | 0 |
| **Total** | **13** | **0** | **0** |

### Pruebas de sistema (Failsafe)

| Clase | Tests | Fallos | Errores |
|-------|-------|--------|---------|
| `RegistryControllerIT` | 7 | 0 | 0 |
| **Total** | **7** | **0** | **0** |

### Ejecucion con Newman

La coleccion de Postman se ejecuto con Newman:

```
→ 1. Register Valid Person (200)     ✓ 2 assertions
→ 2. Register Duplicated Person (409) ✓ 2 assertions
→ 3. Register Underage Person (422)  ✓ 2 assertions
→ 4. Register Dead Person (422)      ✓ 2 assertions
→ 5. Register Invalid ID (400)       ✓ 2 assertions
→ 6. Register Invalid Gender (400)   ✓ 2 assertions
→ 7. Register Missing Fields (400)   ✓ 2 assertions

┌─────────────────────────┬──────────────────┬──────────────────┐
│                         │         executed │           failed │
├─────────────────────────┼──────────────────┼──────────────────┤
│              iterations │                1 │                0 │
│                requests │                7 │                0 │
│            assertions   │               14 │                0 │
└─────────────────────────┴──────────────────┴──────────────────┘
```

**Total general: 20 tests, 0 fallos.**

## Archivos de pruebas

| Archivo | Tipo | Codigo |
|---------|------|--------|
| `RegistryTest.java` | H2 Integration | [ver](../registraduria/src/test/java/edu/unisabana/tyvs/registry/application/usecase/RegistryTest.java) |
| `RegistryWithMockTest.java` | Mockito | [ver](../registraduria/src/test/java/edu/unisabana/tyvs/registry/application/usecase/RegistryWithMockTest.java) |
| `RegistryControllerIT.java` | HTTP System | [ver](../registraduria/src/test/java/edu/unisabana/tyvs/registry/delivery/rest/RegistryControllerIT.java) |
