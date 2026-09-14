# 3. Pruebas de integración con H2

Estas pruebas ejercitan **`Registry` + `RegistryRepository` + SQL real** juntos.
No hay mocks: se abre una base de datos, se escribe y se comprueba lo que quedó.

Archivo: [`RegistryIT.java`](https://github.com/EthianWhor/Taller---Pruebas-de-Integraci-n/blob/main/registraduria/src/test/java/edu/unisabana/tyvs/registry/application/usecase/RegistryIT.java) — 6 pruebas.

---

## Cómo se conectan las capas

```text
RegistryIT
   │
   │  new RegistryRepository("jdbc:h2:mem:regdb_usecase_it;DB_CLOSE_DELAY=-1")
   │  new Registry(repo)          ← inyección por constructor
   ▼
Registry.registerVoter(person)
   │  valida las reglas de dominio
   │  repo.existsById(id) ──────▶ SELECT 1 FROM registry WHERE id = ?
   │  repo.save(...)      ──────▶ INSERT INTO registry(...) VALUES(...)
   ▼
                              H2 en memoria
```

La prueba construye las dos piezas y las une. Todo lo que pasa después es
código de producción: el mismo `Registry` y el mismo `RegistryRepository` que
corren en la aplicación real. Lo único distinto es la URL de la base de datos.

---

## El montaje

```java
private static final String JDBC_URL = "jdbc:h2:mem:regdb_usecase_it;DB_CLOSE_DELAY=-1";

@Before
public void setup() throws Exception {
    RegistryRepository repository = new RegistryRepository(JDBC_URL);
    repository.initSchema();   // Arrange: crear la tabla
    repository.deleteAll();    // Arrange: estado limpio para cada prueba

    repo = repository;
    registry = new Registry(repo);
}
```

Dos detalles que parecen rutina y no lo son:

**El nombre de la base es exclusivo de esta clase** (`regdb_usecase_it`). H2 con
`DB_CLOSE_DELAY=-1` sobrevive mientras viva la JVM, y Failsafe reutiliza la JVM
entre clases. Compartir el nombre haría que una cédula insertada aquí
reapareciera en `RegistryControllerIT`.

**El `deleteAll()` está en el `@Before`, no en un `@After`.** La diferencia
importa cuando una prueba falla a mitad: con limpieza al final, la basura se
queda y contamina la siguiente. Con limpieza al principio, cada prueba se
garantiza a sí misma el estado que necesita, sin depender de que las anteriores
se hayan portado bien.

---

## Los seis casos

Todos siguen **AAA (Arrange – Act – Assert)** y nombres que dicen qué se espera.

### 1 y 2 — Se registra, y no dos veces

```java
@Test
public void shouldRegisterValidPerson() throws Exception {
    // Arrange
    Person p1 = new Person("Ana", 100, 30, Gender.FEMALE, true);

    // Act
    RegisterResult result = registry.registerVoter(p1);

    // Assert: el resultado Y el efecto real en la base de datos
    assertEquals(RegisterResult.VALID, result);
    assertTrue(repo.existsById(100));
}
```

Las dos aserciones son distintas. La primera comprueba lo que **devolvió** el
caso de uso; la segunda, lo que **quedó** en la tabla. Sin la segunda, un
`registerVoter` que devolviera `VALID` sin guardar nada pasaría la prueba.

`shouldPersistValidVoterAndRejectDuplicates()` registra la misma cédula dos
veces y espera `VALID` y luego `DUPLICATED`. Es el caso que da sentido a tener
base de datos: la unicidad la garantiza la tabla, no una variable en memoria.

### 3, 4 y 5 — Los rechazos no dejan rastro

```java
@Test
public void shouldReturnUnderageAndPersistNothing() throws Exception {
    // Arrange
    Person menor = new Person("Sara", 110, 17, Gender.FEMALE, true);

    // Act
    RegisterResult result = registry.registerVoter(menor);

    // Assert
    assertEquals(RegisterResult.UNDERAGE, result);
    assertFalse("un menor de edad no debe quedar en la tabla", repo.existsById(110));
}
```

Los tres casos —`UNDERAGE` (17 años), `INVALID_AGE` (edad `-1`) y `DEAD`— siguen
este patrón: veredicto correcto **y tabla vacía**.

La segunda aserción es la razón de ser de estas pruebas. La versión con mock
comprueba `verify(repo, never()).save(...)`, que demuestra que *el caso de uso
no llamó* al repositorio. No demuestra que la fila no esté. Preguntarle a la
base de datos sí.

`INVALID_AGE` y `UNDERAGE` se prueban por separado a propósito: son clases de
equivalencia distintas, aunque el código las resuelva en dos líneas contiguas.

### 6 — Los datos que quedaron son los que se mandaron

```java
@Test
public void shouldPersistExactlyTheDataThatWasRegistered() throws Exception {
    // Arrange
    Person p = new Person("Camila", 113, 29, Gender.FEMALE, true);

    // Act
    RegisterResult result = registry.registerVoter(p);
    RegistryRecord almacenado = ((RegistryRepository) repo).findById(113)
            .orElseThrow(() -> new AssertionError("la fila no quedo en la tabla"));

    // Assert
    assertEquals(RegisterResult.VALID, result);
    assertEquals(113, almacenado.getId());
    assertEquals("Camila", almacenado.getName());
    assertEquals(29, almacenado.getAge());
    assertTrue(almacenado.isAlive());
}
```

Esta es la única prueba que detecta una escritura con las columnas cruzadas.
`existsById` responde `true` aunque el nombre se hubiera guardado en la columna
de la edad — hay *una fila con ese id*, y eso es todo lo que sabe. Solo leerla y
compararla campo por campo descubre el error.

Es también la única de las seis que ejercita `findById`, y con ello
`RegistryRecord`, que antes de existir esta prueba tenía **0 % de cobertura**.

---

## Por qué H2 y qué no garantiza

| A favor | En contra |
|---------|-----------|
| Arranca en milisegundos | **No es PostgreSQL** |
| No necesita instalar nada | dialecto SQL distinto |
| Aislada por prueba | tipos y transacciones distintos |
| Corre en cualquier CI | una prueba verde aquí no garantiza producción |

La segunda columna no es teórica. En este proyecto hay una divergencia medida:
`SELECT "name" FROM registry` funciona en PostgreSQL y **falla en H2**, porque
H2 pliega los identificadores sin comillas a mayúsculas y PostgreSQL a
minúsculas. Está documentada en [Testcontainers](06-Testcontainers) y probada
por `RegistryRepositoryPostgresIT.shouldResolveQuotedLowercaseIdentifier()`.

De ahí el reparto que usa este proyecto: **H2 para el ciclo de todos los días**
—rápido, sin Docker, corre en cualquier máquina— y **Testcontainers para lo que
depende del motor**.

---

## Resultado

```text
[INFO] Running edu.unisabana.tyvs.registry.application.usecase.RegistryIT
[INFO] Tests run: 6, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.829 s
```

Seis pruebas en menos de un segundo, con base de datos real de por medio.
