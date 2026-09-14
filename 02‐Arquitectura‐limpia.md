# 2. Arquitectura limpia

El proyecto está dividido en cuatro capas. La división no es decorativa: es lo
que permite que la misma clase se pueda probar con un mock, con H2 y con
PostgreSQL sin tocar una línea de código de producción.

---

## Las capas

```text
                    ┌──────────────────────────────────────┐
   HTTP  ─────────▶ │  delivery/rest                       │
                    │    RegistryController                │
                    │    RegistryExceptionHandler          │
                    └───────────────┬──────────────────────┘
                                    │ llama
                    ┌───────────────▼──────────────────────┐
                    │  application                         │
                    │    usecase/  Registry                │
                    │    port/out/ RegistryRepositoryPort  │◀── interfaz
                    └───────────────┬──────────────────────┘
                                    │ depende de la INTERFAZ,
                                    │ no de la implementación
                    ┌───────────────▼──────────────────────┐
                    │  infrastructure/persistence          │
                    │    RegistryRepository  (JDBC)        │──▶ H2 / PostgreSQL
                    │    RegistryRecord                    │
                    └──────────────────────────────────────┘

                    ┌──────────────────────────────────────┐
                    │  domain/model                        │
                    │    Person · Gender · RegisterResult  │  sin dependencias
                    └──────────────────────────────────────┘
```

| Capa | Contenido | De qué depende |
|------|-----------|----------------|
| `domain/model` | `Person`, `Gender`, `RegisterResult` | de nada |
| `application` | `Registry` (el caso de uso) y `RegistryRepositoryPort` (el puerto) | del dominio |
| `infrastructure` | `RegistryRepository` (JDBC), `RegistryRecord` | del puerto que implementa |
| `delivery` | `RegistryController`, `RegistryExceptionHandler` | del caso de uso |
| `config` | `RegistryConfig` — el cableado | de todas |

---

## La regla que lo sostiene

**Las dependencias apuntan hacia adentro.** `Registry` no conoce a
`RegistryRepository`; conoce a `RegistryRepositoryPort`, una interfaz que vive
en su propia capa:

```java
public class Registry {
    private final RegistryRepositoryPort repo;

    public Registry(RegistryRepositoryPort repo) {
        this.repo = repo;
    }
}
```

Ese constructor es, literalmente, lo que hace posible todo el taller. Como
`Registry` recibe el puerto en vez de construirlo, quien lo instancie decide
qué le entrega:

| Quién lo construye | Qué le pasa | Qué se está probando |
|--------------------|-------------|----------------------|
| `RegistryWithMockTest` | un mock de Mockito | la lógica, sin IO |
| `RegistryIT` | `RegistryRepository` sobre H2 | lógica + SQL real |
| `RegistryRepositoryPostgresIT` | el mismo, sobre PostgreSQL en Docker | el dialecto real |
| `RegistryConfig` (producción) | el mismo, sobre la BD configurada | el sistema |

Cuatro escenarios, **cero cambios** en `Registry`. Si el caso de uso hiciera
`new RegistryRepository(...)` por su cuenta, no habría manera de probarlo sin
base de datos y las pruebas unitarias de este taller no existirían.

---

## Dónde vive el cableado

En [`RegistryConfig`](https://github.com/EthianWhor/Taller---Pruebas-de-Integraci-n/blob/main/registraduria/src/main/java/edu/unisabana/tyvs/registry/config/RegistryConfig.java),
y en un solo sitio:

```java
@Bean
public RegistryRepositoryPort registryRepositoryPort(
        @Value("${registry.jdbc-url:jdbc:h2:mem:regdb;DB_CLOSE_DELAY=-1}") String jdbcUrl)
        throws Exception {
    RegistryRepository repo = new RegistryRepository(jdbcUrl);
    repo.initSchema();
    return repo;
}
```

Que la URL venga de una propiedad tiene una consecuencia directa en las
pruebas: cada prueba de sistema puede pedir **su propia base de datos** sin
tocar configuración de producción.

```java
@TestPropertySource(properties = "registry.jdbc-url=jdbc:h2:mem:regdb_ctrl_it;DB_CLOSE_DELAY=-1")
```

Esto no es un detalle. H2 con `DB_CLOSE_DELAY=-1` sobrevive mientras viva la
JVM, y Surefire y Failsafe **reutilizan la JVM entre clases de prueba**. Sin un
nombre distinto por clase, una cédula insertada en una prueba reaparece en otra
y el resultado depende del orden de ejecución — el tipo de fallo intermitente
que cuesta días encontrar.

---

## Lo que las pruebas de sistema no deben hacer

`RegistryControllerIT` **no declara beans propios**. Podría: sería fácil montar
un contexto a medida con su repositorio y su caso de uso. Sería un error.

Si la prueba define su propio cableado, está probando *el cableado de la
prueba*, no el de producción. Un fallo en `RegistryConfig` —el bean mal
construido, el esquema sin inicializar— pasaría desapercibido, que es
justamente lo que una prueba de sistema debería atrapar.

---

## Qué aporta esta arquitectura a las pruebas

| Decisión de diseño | Qué habilita |
|--------------------|--------------|
| Inyección por constructor | sustituir el repositorio por un mock |
| Puerto como interfaz | H2 y PostgreSQL sin tocar el caso de uso |
| Dominio sin dependencias | probar las reglas sin arrancar Spring |
| URL de la BD por propiedad | una base aislada por clase de prueba |
| `@RestControllerAdvice` aparte | traducir errores sin ensuciar el controlador |

La última merece una nota. `RegistryExceptionHandler` mantiene el controlador
limpio de `try/catch` y concentra en un sitio la decisión de qué código HTTP
corresponde a cada fallo:

| Excepción | Respuesta | Por qué |
|-----------|-----------|---------|
| `IllegalArgumentException` | `400 INVALID_INPUT` | género fuera del enum: culpa del cliente |
| `MethodArgumentNotValidException` | `400 INVALID_INPUT` | campo obligatorio ausente: culpa del cliente |
| `HttpMessageNotReadableException` | `400 MALFORMED_JSON` | JSON roto: culpa del cliente |
| `RegistryPersistenceException` | `503 PERSISTENCE_ERROR` | la base de datos falló: **no** es culpa del cliente |

La última fila es la que justifica tener la excepción propia. `Registry` envuelve
cualquier fallo del puerto en `RegistryPersistenceException` en vez de dejar
escapar la `SQLException`. Gracias a eso, la capa de delivery puede distinguir
*"mandaste mal los datos"* (400, no reintentes igual) de *"la base de datos está
caída"* (503, reintenta más tarde) — dos consejos opuestos para el cliente.

---

## Código

- [`Registry.java`](https://github.com/EthianWhor/Taller---Pruebas-de-Integraci-n/blob/main/registraduria/src/main/java/edu/unisabana/tyvs/registry/application/usecase/Registry.java) — el caso de uso
- [`RegistryRepositoryPort.java`](https://github.com/EthianWhor/Taller---Pruebas-de-Integraci-n/blob/main/registraduria/src/main/java/edu/unisabana/tyvs/registry/application/port/out/RegistryRepositoryPort.java) — el puerto
- [`RegistryRepository.java`](https://github.com/EthianWhor/Taller---Pruebas-de-Integraci-n/blob/main/registraduria/src/main/java/edu/unisabana/tyvs/registry/infrastructure/persistence/RegistryRepository.java) — el adaptador JDBC
- [`RegistryController.java`](https://github.com/EthianWhor/Taller---Pruebas-de-Integraci-n/blob/main/registraduria/src/main/java/edu/unisabana/tyvs/registry/delivery/rest/RegistryController.java) — la capa de entrega
- [`RegistryExceptionHandler.java`](https://github.com/EthianWhor/Taller---Pruebas-de-Integraci-n/blob/main/registraduria/src/main/java/edu/unisabana/tyvs/registry/delivery/rest/RegistryExceptionHandler.java) — traducción de errores
- [`RegistryConfig.java`](https://github.com/EthianWhor/Taller---Pruebas-de-Integraci-n/blob/main/registraduria/src/main/java/edu/unisabana/tyvs/registry/config/RegistryConfig.java) — el cableado
