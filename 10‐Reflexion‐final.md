# 10. Reflexión final

Las cuatro preguntas del enunciado.

---

## ¿Qué capas fueron más difíciles de probar y por qué?

**La más fácil, con diferencia, fue `application`.** `Registry` está al 100 % de
cobertura y sus once pruebas con mock corren en menos de dos segundos. La razón
es una sola línea:

```java
public Registry(RegistryRepositoryPort repo) { this.repo = repo; }
```

Recibe su colaborador en vez de construirlo. No hay nada que interceptar, nada
que parchear, nada que arrancar.

**La más difícil fue `infrastructure`.** `RegistryRepository` es la única clase
que habla con el mundo exterior, y eso trae dos problemas que las demás no
tienen:

*Los caminos de error no se pueden provocar.* El `rollback` cuando el `INSERT`
falla exige que la base de datos falle en un instante concreto. Con H2 no hay
manera razonable de conseguirlo; contra PostgreSQL se llega parcialmente con
`shouldRejectOversizedName()`, y esa prueba necesita Docker.

*El motor de pruebas no es el de producción.* H2 responde distinto que
PostgreSQL —lo demuestra `shouldResolveQuotedLowercaseIdentifier()`— así que una
prueba verde contra H2 no garantiza nada. Es la única capa donde hizo falta
levantar un contenedor para tener una respuesta fiable.

**`delivery` fue el caso interesante**: fácil de ejercitar, difícil de ejercitar
*bien*. Levantar la aplicación y mandar un JSON es trivial. Lo costoso fue darse
cuenta de **qué JSON mandar**: el defecto que se encontró estaba en un campo
ausente, un caso que no se le ocurre a nadie mientras piensa en objetos Java,
donde los campos siempre están.

**`domain` no fue difícil, fue engañosa.** `Person`, `Gender` y `RegisterResult`
son datos sin lógica: se cubren solas al usarlas. Eso da un 96,8 % que no
significa nada — no hay comportamiento que verificar ahí.

---

## ¿Qué beneficios observas en usar mocks frente a H2 o base real?

Los mocks aportaron tres cosas concretas en este proyecto:

**Velocidad, que cambia el hábito.** Once pruebas en 1,9 s frente a siete en
6,7 s. La diferencia no es el reloj, es que una suite rápida se ejecuta **cada
vez que se guarda un archivo** y una lenta se ejecuta cuando toca.

**Escenarios imposibles de montar de otra forma.** Este es el beneficio real:

```java
when(repo.existsById(9)).thenThrow(new java.sql.SQLException("conexion perdida"));
```

*"La conexión se cae a mitad de la operación"* no se puede reproducir con una
base de datos real sin apagar el motor en el momento exacto. Con un doble es una
línea. Y es un caso que importa: verifica que `Registry` traduce el fallo a su
propia excepción en vez de dejar escapar la `SQLException`.

**Aserciones sobre lo que *no* pasó.** `verify(repo, never()).save(...)` afirma
que rechazar a un menor de edad no cuesta ni una consulta. Una base de datos no
puede responder esa pregunta.

**Y el límite, que es igual de importante.** Un mock siempre responde lo que le
dijimos. Si el SQL de `RegistryRepository` estuviera roto, las once pruebas con
mock seguirían en verde. Por eso `RegistryIT` existe y pregunta por el estado
real:

| Con mock | Con H2 |
|----------|--------|
| `verify(repo, never()).save(...)` | `assertFalse(repo.existsById(110))` |
| *el caso de uso no llamó al repositorio* | *la fila no está en la tabla* |

La segunda es la pregunta que de verdad importaba.

La conclusión práctica es un reparto, no una preferencia: **mocks para la
lógica y los escenarios imposibles; base de datos real para todo lo que
signifique "quedó guardado"**.

---

## ¿Cómo mejorarías el diseño de `RegistryController` o `RegistryRepository` para facilitar las pruebas?

**`RegistryController` — la conversión no debería estar ahí.**

```java
Person p = new Person(dto.getName(), dto.getId(), dto.getAge(),
        Gender.valueOf(dto.getGender()), dto.isAlive());
```

Ese `Gender.valueOf(...)` fue exactamente el origen del
[Defecto 06](https://github.com/EthianWhor/Taller---Pruebas-de-Integraci-n/blob/main/defectos.md), y no por casualidad:
convertir un DTO a un objeto de dominio es lógica, y está metida dentro de un
método que además enruta, deserializa y responde. Para probarla hay que levantar
la aplicación entera.

Extraerla a un `PersonMapper` —una clase sin Spring, sin HTTP, sin nada—
permitiría probar la conversión con pruebas unitarias de milisegundos, incluidos
los casos raros: campo nulo, cadena vacía, valor fuera del enum. El controlador
se quedaría con lo suyo: recibir, delegar, responder.

**`RegistryRepository` — abrir una conexión por operación.**

```java
private Connection getConnection() throws SQLException {
    return DriverManager.getConnection(jdbcUrl, username, password);
}
```

Cada `existsById` y cada `save` abren y cierran su propia conexión con
`DriverManager`. Trae dos consecuencias:

*No se pueden probar los fallos de conexión.* Como la conexión se crea dentro
del método, no hay dónde meter un doble que falle. Si el repositorio recibiera
un `DataSource` por constructor —como recibe la URL ahora— se le podría inyectar
uno que lance `SQLException` y probar el `rollback` sin Docker. Es justo la
cobertura que hoy falta.

*No hay forma de agrupar dos operaciones en una transacción.* `existsById` y
`save` corren en conexiones distintas, así que entre la comprobación y la
inserción hay una ventana en la que otro proceso puede insertar la misma cédula.
Es un defecto latente que ninguna prueba actual detecta, porque todas son de un
solo hilo. Un `DataSource` inyectado también lo arreglaría.

El patrón se repite: **las dos mejoras son la misma mejora** —recibir el
colaborador en vez de construirlo— que es lo que ya hace `Registry` y lo que lo
convirtió en la clase más fácil de probar del proyecto.

---

## ¿Qué aprendiste sobre integración continua (CI) al ejecutar tus pruebas con Maven y JaCoCo?

**Que el ciclo de vida de Maven es una decisión de diseño, no burocracia.** La
separación `*Test` / `*IT` reparte las pruebas en dos ciclos con propósitos
distintos: uno rápido que corre siempre, otro completo que corre antes de
integrar. Nombrar mal un archivo no es un detalle de estilo — mete una prueba de
base de datos en el ciclo rápido y lo arruina para todos.

**Que la parte difícil de un pipeline es saber qué está midiendo.** Este
proyecto tenía las cuatro ejecuciones de JaCoCo bien declaradas y aun así no
producía una cifra global: los dos `.exec` nunca se fundían
([Defecto 07](https://github.com/EthianWhor/Taller---Pruebas-de-Integraci-n/blob/main/defectos.md)). Un pipeline que
publica un número que nadie ha comprobado qué significa es peor que uno que no
publica nada, porque genera confianza sin respaldo.

**Que un umbral solo sirve si puede fallar.** Se podría añadir un
`jacoco:check` con la regla del 80 % y `haltOnFailure`, de forma que la build
rompa si la cobertura baja. No se hizo aquí a propósito: sin Docker, las
pruebas de Testcontainers se omiten y el umbral fallaría por una razón ajena al
código. Eso mismo enseña algo sobre CI: **los umbrales necesitan un entorno
determinista**, y por eso los pipelines fijan versiones de imagen y garantizan
Docker en vez de dejarlo al azar.

**Que el peligro real del CI es el falso verde.** Las tres formas de conseguir
`BUILD SUCCESS` sin haber probado nada —`mvn test` en vez de `verify`, vintage
excluido dejando `Tests run: 0`, Testcontainers omitiendo sin Docker— tienen
algo en común: **nadie se entera**. Un pipeline que solo mira el color del icono
las deja pasar las tres. Uno útil vigila también el número de pruebas
ejecutadas y de omitidas.

Con `mvn clean verify` funcionando de punta a punta, el paso a GitHub Actions es
mecánico: un workflow que ejecute ese comando en cada `push`, que rechace el
merge si falla y que publique el reporte combinado. Eso es lo que convertiría
estas 35 pruebas en una red de seguridad de verdad — una que corre sola, en cada
commit, en vez de cuando alguien se acuerda de ejecutarla.
