# 1. Tipos de pruebas

Las tres categorías del taller no se distinguen por la herramienta que usan, ni
por lo rápido que corren. Se distinguen por **cuánto sistema real ejecutan** y,
en consecuencia, por **qué clase de defecto pueden ver**.

---

## La tabla

| | Unitaria | Integración | Sistema |
|---|---|---|---|
| **Qué ejecuta** | una clase aislada | dos o más componentes reales juntos | la aplicación completa |
| **Colaboradores** | reemplazados por dobles | reales | reales |
| **Punto de entrada** | un método Java | un método Java | la interfaz pública (HTTP) |
| **Ejemplo aquí** | `RegistryWithMockTest` | `RegistryIT` | `RegistryControllerIT` |
| **Nombre del archivo** | `*Test.java` | `*IT.java` | `*IT.java` |
| **Quién la ejecuta** | Surefire (`mvn test`) | Failsafe (`mvn verify`) | Failsafe (`mvn verify`) |
| **Duración típica** | milisegundos | décimas de segundo | segundos |

---

## Qué ve cada una, con el mismo caso

Tomemos un solo escenario —*intentar registrar a alguien de 17 años*— y
sigamos qué comprueba realmente cada técnica.

**Unitaria, con mock.** `RegistryWithMockTest.shouldRejectUnderageWithoutTouchingRepository()`
llama a `registerVoter` con un `Person` de 17 años y comprueba dos cosas: que
devuelve `UNDERAGE` y que `verify(repo, never()).save(...)`.

Lo que demuestra: el caso de uso **no llamó** al repositorio.
Lo que no demuestra: que la tabla esté vacía. Si otro camino del código
escribiera esa fila, esta prueba seguiría en verde.

**Integración, con H2.** `RegistryIT.shouldReturnUnderageAndPersistNothing()`
hace lo mismo contra una base de datos real y luego pregunta
`repo.existsById(110)`, esperando `false`.

Lo que demuestra: **la fila no está**. Esa es la pregunta que de verdad
importaba, y solo se puede responder mirando el estado real.

**Sistema, por HTTP.** `RegistryControllerIT.shouldReturnUnderageWhenPersonIsMinor()`
manda el JSON por la red y comprueba `200` con cuerpo `UNDERAGE`.

Lo que demuestra: que el veredicto **llega al cliente**, atravesando la
serialización JSON, el enrutado, la conversión del enum a texto y el código de
estado. Nada de eso lo ejercitan las dos anteriores.

Las tres prueban "menor de edad". Ninguna sobra.

---

## El defecto que solo vio una

En este proyecto hay un ejemplo real y verificable. Un `POST /register` con el
campo `gender` **ausente** devolvía `HTTP 500` en vez de `400`
([Defecto 06](https://github.com/EthianWhor/Taller---Pruebas-de-Integraci-n/blob/main/defectos.md)).

Ninguna prueba unitaria ni de integración podía verlo, y la razón es
estructural: las dos construyen el objeto desde Java —

```java
Person p = new Person("Sara", 110, 17, Gender.FEMALE, true);
```

— donde `gender` es un `Gender` y **nunca puede faltar**. El caso "el campo no
viene" no existe en Java. Existe únicamente en JSON, donde una clave puede
sencillamente no estar. Solo una prueba que entre por HTTP puede llegar ahí.

Es la definición operativa de por qué se escriben pruebas de sistema: no para
repetir con más lentitud lo que ya se probó, sino para cubrir el tramo que las
otras no pueden alcanzar.

---

## La convención de nombres no es cosmética

Maven decide **qué plugin ejecuta qué** por el nombre del archivo:

- `*Test.java` → Surefire → fase `test`
- `*IT.java` → Failsafe → fase `verify`

De ahí una regla dura: **una prueba que abre una base de datos nunca debe
llamarse `*Test`**. La metería en el ciclo rápido, que dejaría de ser rápido y
empezaría a fallar por razones ajenas al código.

La otra mitad de la regla importa igual: **verificar el trabajo con `mvn test`
no prueba ninguna integración**. Da `BUILD SUCCESS` porque los `*IT` ni se
ejecutaron.

```bash
mvn test     # 14 pruebas — solo las unitarias
mvn verify   # 14 + 21 — añade integración y sistema
```

---

## El falso verde más peligroso

El `pom.xml` declara `junit-vintage-engine`, y hay una tentación razonable de
quitarlo: *"si uso JUnit 4, ¿para qué quiero JUnit 5?"*. Es al revés. Vintage
**es** el motor que ejecuta las pruebas JUnit 4 sobre la plataforma de JUnit 5.

Si se excluye, las pruebas dejan de correr **en silencio**:

```text
Tests run: 0, Failures: 0, Errors: 0
BUILD SUCCESS
```

Nada falla. Simplemente no se prueba nada. Es el fallo más difícil de detectar
de todo el taller, porque el único síntoma es un número que nadie mira.

De ahí una costumbre que vale para cualquier proyecto: **leer el número de
pruebas ejecutadas, no solo el color de la build**.

---

## Código

- Unitarias: [`RegistryWithMockTest.java`](https://github.com/EthianWhor/Taller---Pruebas-de-Integraci-n/blob/main/registraduria/src/test/java/edu/unisabana/tyvs/registry/application/usecase/RegistryWithMockTest.java)
- Integración: [`RegistryIT.java`](https://github.com/EthianWhor/Taller---Pruebas-de-Integraci-n/blob/main/registraduria/src/test/java/edu/unisabana/tyvs/registry/application/usecase/RegistryIT.java)
- Sistema: [`RegistryControllerIT.java`](https://github.com/EthianWhor/Taller---Pruebas-de-Integraci-n/blob/main/registraduria/src/test/java/edu/unisabana/tyvs/registry/delivery/rest/RegistryControllerIT.java)
- Configuración de Surefire y Failsafe: [`pom.xml`](https://github.com/EthianWhor/Taller---Pruebas-de-Integraci-n/blob/main/registraduria/pom.xml)
