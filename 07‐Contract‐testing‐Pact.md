# 7. Contract testing con Pact

Hay un hueco que ninguna de las técnicas anteriores cubre, y Pact existe para
taparlo.

---

## El hueco

Un mock **siempre responde lo que le dijimos que respondiera**. Si el servicio
real cambia su contrato —renombra un campo, cambia un código de estado, deja de
aceptar un formato— el mock del consumidor sigue en verde y el fallo aparece en
producción.

La prueba de sistema tampoco lo cubre: `RegistryControllerIT` verifica al
proveedor **contra sí mismo**, sin saber qué espera nadie de él.

```text
                  ¿Qué NO se prueba aquí?
                              │
   consumidor ──── mock ──────┤────── proveedor ──── sus propias pruebas
   (certificados)             │       (registraduria)
                              │
              que lo que el mock finge coincida
              con lo que el proveedor hace de verdad
```

Pact cierra esa brecha sin necesidad de levantar los dos servicios a la vez.

---

## Cómo funciona

1. **El consumidor declara qué espera.** Su prueba corre contra un servidor
   simulado que se comporta según esa declaración.
2. **Como subproducto se genera un archivo de pacto** en `target/pacts/`.
3. **El proveedor verifica**, en su propio pipeline, que sigue cumpliéndolo.

Lo valioso: los dos lados se ejecutan por separado. El consumidor nunca arranca
al proveedor y el proveedor nunca arranca al consumidor.

---

## El consumidor de este taller

`CertificadoService` emite certificados electorales. Para decidir si emite uno,
le pregunta a la Registraduría:

```java
public String emitirCertificado(int id, String nombre, int edad, String genero, boolean vivo) {
    String resultado = registraduria.registrarVotante(id, nombre, edad, genero, vivo);
    if (!"VALID".equals(resultado)) {
        return null;
    }
    return "CERT-" + id;
}
```

Todo el servicio depende de una cadena de texto que llega por HTTP desde otro
sistema. Si la Registraduría dejara de responder `"VALID"` y empezara a
responder `{"status":"VALID"}`, este código dejaría de emitir certificados y
**ninguna prueba del proveedor lo notaría**.

---

## Lado consumidor

Archivo: [`CertificadoServicePactTest.java`](https://github.com/EthianWhor/Taller---Pruebas-de-Integraci-n/blob/main/registraduria/src/test/java/edu/unisabana/tyvs/certificados/CertificadoServicePactTest.java) — 3 interacciones.

```java
@Pact(consumer = "certificados", provider = "registraduria")
public RequestResponsePact votanteValido(PactDslWithProvider builder) {
    return builder
            .given("no hay ningun votante registrado con id 900")
            .uponReceiving("un registro de votante valido")
            .path("/register")
            .method("POST")
            .headers(JSON)
            .body("{\"name\":\"Ana\",\"id\":900,\"age\":30,\"gender\":\"FEMALE\",\"alive\":true}")
            .willRespondWith()
            .status(200)
            .body("VALID")
            .toPact();
}
```

El pacto describe la **forma** del intercambio, no la lógica del proveedor. Al
consumidor no le importa *por qué* la Registraduría considera válida a esta
persona; le importa recibir `200` y el texto `VALID`.

El `given(...)` nombra el **estado** que el proveedor necesita tener para que
esa respuesta sea la esperada. El consumidor solo lo nombra; montarlo es
responsabilidad del proveedor.

### Las tres interacciones

| Interacción | Estado previo | Respuesta esperada | Qué hace el consumidor |
|-------------|---------------|--------------------|------------------------|
| votante válido | no existe el id 900 | `200` + `VALID` | emite `CERT-900` |
| votante duplicado | ya existe el id 901 | `200` + `DUPLICATED` | no emite |
| votante menor de edad | no existe el id 902 | `200` + `UNDERAGE` | no emite |

Las dos últimas se parecen en el resultado —no hay certificado— y se distinguen
en la razón. Al consumidor le importa la diferencia: `DUPLICATED` significa que
la persona **ya tiene** uno; `UNDERAGE`, que no lo tendrá con esa edad. Y
ninguna de las dos es un fallo de red que convenga reintentar.

Esa es justamente la confusión que un contrato evita: sin él, es fácil que el
consumidor trate cualquier respuesta distinta de `VALID` como un error genérico
y reintente indefinidamente algo que nunca va a cambiar.

---

## Lado proveedor

Archivo: [`RegistraduriaProviderPactIT.java`](https://github.com/EthianWhor/Taller---Pruebas-de-Integraci-n/blob/main/registraduria/src/test/java/edu/unisabana/tyvs/registry/delivery/rest/RegistraduriaProviderPactIT.java)

```java
@Provider("registraduria")
@PactFolder("target/pacts")
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
class RegistraduriaProviderPactIT {

    @TestTemplate
    @ExtendWith(PactVerificationInvocationContextProvider.class)
    void verificarPacto(PactVerificationContext context) {
        context.verifyInteraction();
    }

    @State("no hay ningun votante registrado con id 900")
    void sinVotante900() throws Exception {
        repo.deleteAll();
    }

    @State("ya existe un votante registrado con id 901")
    void conVotante901() {
        registry.registerVoter(new Person("Luis", 901, 40, Gender.MALE, true));
    }

    @State("no hay ningun votante registrado con id 902")
    void sinVotante902() throws Exception {
        repo.deleteAll();
    }
}
```

Cada `@State` corresponde a un `given(...)` del pacto y prepara el estado que
esa interacción necesita. Pact levanta la aplicación real, reproduce cada
petición del pacto y compara la respuesta.

**El consumidor nunca se levanta.** Solo se lee su pacto.

> En un proyecto real el pacto no se leería de una carpeta local sino de un
> **Pact Broker**, al que el consumidor publica desde su propio pipeline. Con
> `@PactFolder` los dos lados tienen que estar en el mismo repositorio; con un
> broker, el consumidor puede ser un equipo distinto en otra organización.

---

## El pacto generado

Se produce en `target/pacts/certificados-registraduria.json`. Copia en
[`evidencias/certificados-registraduria.json`](https://github.com/EthianWhor/Taller---Pruebas-de-Integraci-n/blob/main/evidencias/certificados-registraduria.json).

Es un archivo legible: describe cada petición y cada respuesta esperada. Ese
archivo **es** el contrato — no la documentación del contrato, el contrato
mismo, en un formato que una máquina verifica.

---

## Cómo comprobar que sirve

La forma de convencerse de que el mecanismo funciona es **romperlo a
propósito**:

1. En `RegistryController`, cambie el retorno de `r.name()` a
   `"{\"status\":\"" + r.name() + "\"}"` — el proveedor ahora responde JSON.
2. Ejecute `mvn verify`.
3. `RegistraduriaProviderPactIT` **falla**: la respuesta ya no coincide con lo
   que el consumidor declaró esperar.
4. Note que `RegistryControllerIT` habría que actualizarlo también, pero
   ninguna prueba del consumidor se enteraría sin el pacto.
5. Revierta el cambio.

Ese fallo es el producto de Pact: el proveedor descubre **en su propio
pipeline, antes de desplegar**, que un cambio suyo va a romper a alguien.

---

## Resultado

```text
[INFO] Running edu.unisabana.tyvs.certificados.CertificadoServicePactTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 4.362 s

[INFO] Running edu.unisabana.tyvs.registry.delivery.rest.RegistraduriaProviderPactIT
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 3.457 s
```

Tres interacciones declaradas por el consumidor, tres verificadas contra el
proveedor real.
