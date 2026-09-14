# 5. Pruebas de sistema (HTTP)

Estas pruebas levantan **la aplicación completa** en un puerto aleatorio y la
ejercitan por HTTP, igual que lo haría un cliente real. No conocen ninguna clase
interna: solo mandan JSON y leen la respuesta.

Archivo: [`RegistryControllerIT.java`](https://github.com/EthianWhor/Taller---Pruebas-de-Integraci-n/blob/main/registraduria/src/test/java/edu/unisabana/tyvs/registry/delivery/rest/RegistryControllerIT.java) — 7 pruebas.

---

## El montaje

```java
@RunWith(SpringRunner.class)
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@TestPropertySource(properties = "registry.jdbc-url=jdbc:h2:mem:regdb_ctrl_it;DB_CLOSE_DELAY=-1")
public class RegistryControllerIT {

    @Autowired
    private TestRestTemplate rest;

    private ResponseEntity<String> register(String json) {
        HttpHeaders headers = new HttpHeaders();
        headers.setContentType(MediaType.APPLICATION_JSON);
        return rest.postForEntity("/register", new HttpEntity<>(json, headers), String.class);
    }
```

Tres decisiones de diseño que conviene notar:

**No declara beans propios.** El cableado real vive en `RegistryConfig`. Si la
prueba lo duplicara, estaría probando su propio cableado en vez del de
producción — y un fallo en la configuración real pasaría desapercibido, que es
justo lo que esta prueba debería atrapar.

**Usa su propia base de datos.** H2 con `DB_CLOSE_DELAY=-1` sobrevive mientras
viva la JVM, y Failsafe reutiliza la JVM entre clases. Sin un nombre distinto,
una cédula insertada aquí reaparecería en otra prueba.

**`RANDOM_PORT`, no un puerto fijo.** Un `8080` ocupado haría fallar la prueba
por una razón que no tiene nada que ver con el código.

---

## Los escenarios

### Los que devuelven 200

| Prueba | JSON enviado | Respuesta |
|--------|--------------|-----------|
| `shouldRegisterValidPerson()` | persona válida | `200` + `VALID` |
| `shouldReturnDuplicatedWhenIdAlreadyRegistered()` | cédula repetida | `200` + `DUPLICATED` |
| `shouldReturnUnderageWhenPersonIsMinor()` | `age: 17` | `200` + `UNDERAGE` |
| `shouldReturnDeadWhenPersonIsNotAlive()` | `alive: false` | `200` + `DEAD` |

Los cuatro devuelven **200 aunque la persona sea rechazada**, y es deliberado:
la petición estaba bien formada y el servidor la contestó. `UNDERAGE` es una
respuesta del negocio, no un error de protocolo. Confundir las dos cosas lleva a
que el cliente reintente peticiones que nunca van a cambiar de resultado.

### Los que devuelven 400

| Prueba | Qué manda | Respuesta |
|--------|-----------|-----------|
| `shouldReturnBadRequestWhenGenderIsNotValid()` | `gender: "X"` | `400` + `INVALID_INPUT` |
| `shouldReturnBadRequestWhenGenderIsMissing()` | sin `gender` | `400` + `INVALID_INPUT` |
| `shouldReturnBadRequestWhenJsonIsMalformed()` | JSON sin cerrar | `400` + `MALFORMED_JSON` |

Aquí el dato que llegó era inutilizable, y el cliente tiene que enterarse de que
el problema es suyo.

---

## Una aserción que parece un detalle y no lo es

```java
// Assert: assertEquals, NO la palabra clave assert de Java.
assertEquals(HttpStatus.OK, resp.getStatusCode());
assertEquals("VALID", resp.getBody());
```

La palabra clave `assert` de Java **solo se evalúa con la JVM arrancada con
`-ea`**. El Test Runner de VS Code no la activa. Una prueba escrita con `assert`
pasaría **siempre**, incluso con la respuesta equivocada — otro falso verde que
no se nota porque nada falla.

---

## El defecto que encontró esta suite

`shouldReturnBadRequestWhenGenderIsMissing()` se escribió para un caso que nadie
había mirado: un JSON bien formado al que le **falta** el campo `gender`.

La primera ejecución:

```text
[ERROR] RegistryControllerIT.shouldReturnBadRequestWhenGenderIsMissing:116
        expected:<400 BAD_REQUEST> but was:<500 INTERNAL_SERVER_ERROR>

java.lang.NullPointerException: Name is null
```

`Gender.valueOf(null)` lanzaba `NullPointerException` y Spring la convertía en
un 500. El análisis completo y la corrección están en el
[Defecto 06](https://github.com/EthianWhor/Taller---Pruebas-de-Integraci-n/blob/main/defectos.md).

Lo relevante para esta página es **por qué solo esta suite podía verlo**.
`RegistryWithMockTest` y `RegistryIT` construyen el objeto desde Java:

```java
Person p = new Person("Sara", 110, 17, Gender.FEMALE, true);
```

donde `gender` es un `Gender` y no puede faltar. El caso *"el campo no viene"*
no existe en Java: existe únicamente en JSON. Solo una prueba que entre por la
interfaz pública llega hasta ahí.

---

## Evidencia de ejecución

Peticiones reales contra la aplicación levantada con
`java -jar target/registraduria-1.0-SNAPSHOT.jar --server.port=8099`.
Salida completa en
[`evidencias/respuestas-http.txt`](https://github.com/EthianWhor/Taller---Pruebas-de-Integraci-n/blob/main/evidencias/respuestas-http.txt).

```text
$ curl -i -X POST http://localhost:8099/register -H 'Content-Type: application/json' \
       -d '{"name":"Ana","id":700,"age":30,"gender":"FEMALE","alive":true}'
HTTP/1.1 200
Content-Type: text/plain;charset=UTF-8

VALID

$ curl -i ... -d '{"name":"AnaDos","id":700,"age":41,"gender":"FEMALE","alive":true}'
HTTP/1.1 200

DUPLICATED

$ curl -i ... -d '{"name":"Sara","id":701,"age":17,"gender":"FEMALE","alive":true}'
HTTP/1.1 200

UNDERAGE

$ curl -i ... -d '{"name":"Juan","id":702,"age":-1,"gender":"MALE","alive":true}'
HTTP/1.1 200

INVALID_AGE

$ curl -i ... -d '{"name":"Pedro","id":703,"age":50,"gender":"MALE","alive":false}'
HTTP/1.1 200

DEAD

$ curl -i ... -d '{"name":"Eva","id":704,"age":30,"gender":"X","alive":true}'
HTTP/1.1 400

INVALID_INPUT

$ curl -i ... -d '{"name":"Eva","id":705,"age":30,"alive":true}'     ← sin gender
HTTP/1.1 400

INVALID_INPUT

$ curl -i ... -d '{"name":"Eva","id":706,"age":30,"gender":"FEMALE","alive":true'
HTTP/1.1 400

MALFORMED_JSON
```

La séptima petición es la que antes devolvía `500`.

---

## Resultado

```text
[INFO] Running edu.unisabana.tyvs.registry.delivery.rest.RegistryControllerIT
[INFO] Tests run: 7, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 6.746 s
```

Casi siete segundos para siete pruebas, frente a menos de dos para las once con
mock. Ese es el precio de levantar la aplicación entera, y es exactamente la
razón por la que estas pruebas se llaman `*IT` y no `*Test`: no pertenecen al
ciclo rápido.
