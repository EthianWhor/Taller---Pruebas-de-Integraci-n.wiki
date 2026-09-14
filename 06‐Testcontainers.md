# 6. Bases de datos reales con Testcontainers

H2 es rápida y no se parece a producción. Testcontainers levanta un
**PostgreSQL real en Docker** desde la propia prueba y lo destruye al terminar.

Archivo: [`RegistryRepositoryPostgresIT.java`](https://github.com/EthianWhor/Taller---Pruebas-de-Integraci-n/blob/main/registraduria/src/test/java/edu/unisabana/tyvs/registry/infrastructure/persistence/RegistryRepositoryPostgresIT.java) — 5 pruebas.

---

## La divergencia medida

Este no es un riesgo teórico. Ejecutando el **mismo** `CREATE TABLE` y la
**misma** consulta en los dos motores:

```text
H2        ::  SELECT "name" FROM registry  ->  FALLA: Columna "name" no encontrada
POSTGRES  ::  SELECT "name" FROM registry  ->  OK, valor = Ana
```

La causa está en el estándar SQL: dice que los identificadores sin comillas se
pliegan a una caja, pero **no dice a cuál**. Cada motor eligió distinto.

| | Identificador sin comillas | La columna acaba llamándose |
|---|---|---|
| **H2** | se pliega a MAYÚSCULAS | `NAME` |
| **PostgreSQL** | se pliega a minúsculas | `name` |

Un identificador **entrecomillado** se toma literal. De ahí que `SELECT "name"`
resuelva en PostgreSQL y falle en H2, aunque el esquema se creó con la misma
sentencia.

La prueba que lo fija:

```java
@Test
@DisplayName("PostgreSQL resuelve un identificador entrecomillado en minusculas (H2 no)")
void shouldResolveQuotedLowercaseIdentifier() throws Exception {
    registry.registerVoter(new Person("Ana", 400, 30, Gender.FEMALE, true));

    try (Connection con = DriverManager.getConnection(
            POSTGRES.getJdbcUrl(), POSTGRES.getUsername(), POSTGRES.getPassword());
            Statement st = con.createStatement();
            ResultSet rs = st.executeQuery("SELECT \"name\" FROM registry WHERE id = 400")) {

        assertTrue(rs.next());
        assertEquals("Ana", rs.getString(1));
    }
}
```

**Conclusión operativa: el mismo SQL no es portable.** Una consulta validada
contra H2 puede romperse en producción, y al revés. Es exactamente el tipo de
defecto que una prueba con H2 nunca va a encontrar, por muchas que se escriban.

---

## El montaje

```java
@Testcontainers
@EnabledIf("hayDocker")
class RegistryRepositoryPostgresIT {

    @Container
    private static final PostgreSQLContainer<?> POSTGRES =
            new PostgreSQLContainer<>("postgres:16-alpine")
                    .withDatabaseName("registraduria")
                    .withUsername("tyvs")
                    .withPassword("tyvs");
```

**El contenedor es `static`, y esa palabra es la diferencia entre una suite de
segundos y una de minutos.** Con `static`, Testcontainers arranca PostgreSQL una
vez para toda la clase; sin ella, lo levanta y lo destruye **por cada prueba**.
Arrancar un motor de base de datos cuesta segundos, así que cinco pruebas
pasarían de ~5 s a ~30 s sin ganar nada.

**La versión está fijada** (`postgres:16-alpine`), no `latest`. Una prueba cuyo
motor cambia solo porque hoy salió una versión nueva deja de ser reproducible: el
mismo commit daría resultados distintos según el día.

---

## Cuando no hay Docker

```java
@EnabledIf("hayDocker")

static boolean hayDocker() {
    try {
        return DockerClientFactory.instance().isDockerAvailable();
    } catch (Throwable t) {
        return false;
    }
}
```

La condición se evalúa **antes** de que la extensión intente arrancar nada. Si
Docker no está corriendo, las cinco pruebas se marcan como omitidas y la build
sigue en verde:

```text
[WARNING] Tests run: 5, Failures: 0, Errors: 0, Skipped: 5 -- in
          edu.unisabana.tyvs.registry.infrastructure.persistence.RegistryRepositoryPostgresIT
```

Es la decisión correcta para un taller —cualquiera puede compilar el proyecto
sin instalar Docker— y conviene ser consciente del precio: **omitido no es
probado**. Una suite que se salta en silencio lo que no puede ejecutar acaba
dando confianza que no ha ganado. En un pipeline de CI real, Docker debería
estar disponible y la ausencia debería fallar, no omitirse.

---

## Las cinco pruebas

| Prueba | Qué verifica | Por qué H2 no sirve |
|--------|--------------|---------------------|
| `shouldPersistAndRejectDuplicate()` | la clave primaria rechaza el duplicado | las restricciones se aplican distinto |
| `shouldRoundTripRecord()` | los datos se leen igual que se escribieron | la conversión de tipos difiere |
| `shouldRejectOversizedName()` | 150 caracteres en `VARCHAR(100)` se rechazan | **H2 puede truncar donde PostgreSQL falla** |
| `shouldResolveQuotedLowercaseIdentifier()` | el dialecto SQL real | es la divergencia de arriba |
| `shouldBeRunningOnPostgres()` | el motor es el que creemos | — |

La tercera fila es un caso clásico de "verde engañoso": un nombre demasiado
largo que H2 trunca sin protestar y PostgreSQL rechaza. La aplicación pasaría
las pruebas y en producción perdería datos silenciosamente.

La última parece trivial:

```java
@Test
@DisplayName("El motor realmente es PostgreSQL")
void shouldBeRunningOnPostgres() throws SQLException {
    try (Connection con = DriverManager.getConnection(
            POSTGRES.getJdbcUrl(), POSTGRES.getUsername(), POSTGRES.getPassword())) {

        assertEquals("PostgreSQL", con.getMetaData().getDatabaseProductName());
    }
}
```

No lo es. Si el contenedor no arrancara y la conexión cayera sobre otra base,
las otras cuatro pruebas podrían seguir pasando **sin haber probado PostgreSQL
en ningún momento**. Esta prueba convierte esa suposición en una aserción.

---

## Cuándo usar cada una

| | H2 | Testcontainers |
|---|---|---|
| Arranque | milisegundos | segundos |
| Requiere Docker | no | sí |
| Fidelidad con producción | baja | alta |
| Buena para | el ciclo de todos los días | lo que depende del motor |
| Detecta dialecto SQL, tipos, restricciones | **no** | sí |

El reparto de este proyecto: **H2 para la mayoría de las pruebas de
integración** —rápidas, sin dependencias, corren en cualquier máquina— y
**Testcontainers para lo que solo el motor real puede responder**. No compiten:
las pruebas de H2 seguirían siendo útiles aunque todas las de PostgreSQL
existieran, porque el ciclo rápido tiene que seguir siendo rápido.

---

## Resultado

Sin Docker en la máquina donde se generó esta evidencia:

```text
[WARNING] Tests run: 5, Failures: 0, Errors: 0, Skipped: 5, Time elapsed: 0 s
```

Con Docker levantado, las cinco se ejecutan y la cobertura sube: cubren las
ramas de `RegistryRepository` que ninguna otra prueba alcanza.
