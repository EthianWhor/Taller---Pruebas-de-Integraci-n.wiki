# 4. Pruebas con Mockito

Mockito reemplaza `RegistryRepositoryPort` por un doble programable. Con eso,
`Registry` se puede ejercitar **sin base de datos**: sin conexión, sin esquema,
sin limpieza entre pruebas.

Archivo: [`RegistryWithMockTest.java`](https://github.com/EthianWhor/Taller---Pruebas-de-Integraci-n/blob/main/registraduria/src/test/java/edu/unisabana/tyvs/registry/application/usecase/RegistryWithMockTest.java) — 11 pruebas.

---

## El montaje

```java
@Before
public void setUp() {
    repo = mock(RegistryRepositoryPort.class);
    registry = new Registry(repo);
}
```

Dos líneas. No hay base de datos que arrancar ni esquema que crear, y por eso
las once pruebas corren en menos de dos segundos.

Esto solo funciona porque `Registry` recibe el puerto por constructor. Si lo
construyera él mismo, no habría dónde meter el doble — ver
[Arquitectura limpia](02-Arquitectura-limpia).

---

## Las tres herramientas y qué demuestra cada una

### `when(...)` — programar la respuesta

```java
when(repo.existsById(7)).thenReturn(true);
```

*"Cuando alguien pregunte por la cédula 7, di que ya existe."* Permite montar
un escenario en una línea que con base de datos costaría un `INSERT` previo.

### `verify(...)` — comprobar que la llamada ocurrió

```java
verify(repo, times(1)).save(8, "Luis", 30, true);
```

No solo que se llamó a `save`, sino **con exactamente esos argumentos**. Si el
caso de uso guardara la edad en el campo del nombre, esta aserción lo detecta.

### `never()` — comprobar que la llamada *no* ocurrió

```java
verify(repo, never()).save(anyInt(), anyString(), anyInt(), anyBoolean());
```

Es la más interesante de las tres, porque afirma algo sobre **lo que no pasó**.
Rechazar a un menor de edad no debería costar ni una consulta a la base de
datos; esta línea lo convierte en un requisito verificable.

---

## Los casos

### Duplicado sin base de datos

```java
@Test
public void shouldReturnDuplicatedWhenRepoSaysExists() throws Exception {
    // Arrange
    when(repo.existsById(7)).thenReturn(true);
    Person p = new Person("Ana", 7, 25, Gender.FEMALE, true);

    // Act
    RegisterResult result = registry.registerVoter(p);

    // Assert
    assertEquals(RegisterResult.DUPLICATED, result);
    verify(repo, never()).save(anyInt(), anyString(), anyInt(), anyBoolean());
}
```

Las dos aserciones cubren cosas distintas: el veredicto, y que ante un duplicado
**no se intente escribir**. La segunda es la que impide que alguien "arregle" el
duplicado dejando que el `INSERT` falle contra la restricción de clave primaria.

### El caso que solo un mock puede montar

```java
@Test
public void shouldWrapPersistenceFailure() throws Exception {
    // Arrange: el puerto falla al consultar
    when(repo.existsById(9)).thenThrow(new java.sql.SQLException("conexion perdida"));
    Person p = new Person("Eva", 9, 30, Gender.FEMALE, true);

    // Act + Assert
    try {
        registry.registerVoter(p);
        fail("Se esperaba RegistryPersistenceException");
    } catch (RegistryPersistenceException expected) {
        assertEquals(java.sql.SQLException.class, expected.getCause().getClass());
    }
}
```

Este es el ejemplo canónico de para qué sirve un mock. *"La conexión se cae a
mitad de la operación"* es prácticamente imposible de provocar con una base de
datos real: habría que apagar el motor en el instante exacto. Con un doble es
una línea.

Y lo que verifica importa: que `Registry` **traduce** el fallo de infraestructura
a su propia excepción en vez de dejar escapar la `SQLException`. Gracias a eso,
la capa de delivery puede responder `503` en vez de `500` — ver
[Arquitectura limpia](02-Arquitectura-limpia).

### Los valores límite

| Prueba | Edad | Espera | Por qué está |
|--------|------|--------|--------------|
| `shouldReturnInvalidAgeWhenAgeIsNegative()` | `-1` | `INVALID_AGE` | dato imposible |
| `shouldReturnUnderageWhenAgeIsZero()` | `0` | `UNDERAGE` | **la frontera** |
| `shouldReturnUnderageWithoutTouchingRepository()` | `17` | `UNDERAGE` | menor de edad |
| `shouldAcceptTheMaximumAge()` | `120` | `VALID` | límite superior válido |
| `shouldReturnInvalidAgeWhenAgeExceedsMaximum()` | `121` | `INVALID_AGE` | pasado el límite |

`shouldReturnUnderageWhenAgeIsZero()` parece redundante y es la más valiosa de
las cinco. `0` es la frontera exacta entre *"dato imposible"* y *"recién nacido
que no puede votar"*. Sin esa prueba, cambiar `age < 0` por `age <= 0` en
`Registry` no rompe nada: la mutación sobrevive y el enum `INVALID_AGE` empieza
a cubrir un caso que no le corresponde.

El orden de las comprobaciones también está probado por implicación. Si
`Registry` preguntara `age < MIN_AGE` **antes** que `age < 0`, la edad `-1`
entraría por la rama de menor de edad e `INVALID_AGE` quedaría inalcanzable —
el enum tendría la constante y el sistema no la usaría jamás.

---

## Aserción de estado frente a aserción de comportamiento

Es la distinción que decide cuándo usar un mock y cuándo no.

| | Con mock | Con H2 |
|---|---|---|
| Pregunta que responde | *¿el caso de uso colaboró bien con su puerto?* | *¿qué quedó en la tabla?* |
| Aserción típica | `verify(repo).save(...)` | `assertTrue(repo.existsById(100))` |
| Detecta | llamadas mal hechas o de más | escrituras mal hechas o ausentes |
| **No** detecta | si el SQL está mal | si el caso de uso llamó de más |

Un mock **siempre responde lo que le dijimos que respondiera**. Esa es su
ventaja —permite montar cualquier escenario— y su límite: si el SQL de
`RegistryRepository` estuviera roto, las once pruebas de este archivo seguirían
en verde. Por eso existe [`RegistryIT`](03-Pruebas-de-integracion-H2).

El mismo límite, un nivel más arriba, es lo que hace falta cubrir con
[contract testing](07-Contract-testing-Pact): si el proveedor real cambia su
contrato, el mock del consumidor sigue verde y el fallo aparece en producción.

---

## Resultado

```text
[INFO] Running edu.unisabana.tyvs.registry.application.usecase.RegistryWithMockTest
[INFO] Tests run: 11, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 1.959 s
```

Estas once son parte de `mvn test`: se ejecutan en cada compilación, porque no
dependen de nada externo. Es exactamente el reparto que justifica la convención
`*Test` / `*IT`.
