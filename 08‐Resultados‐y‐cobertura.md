# 8. Resultados y cobertura

---

## Ejecución

`mvn clean verify` — log completo en
[`evidencias/mvn-clean-verify.log`](https://github.com/EthianWhor/Taller---Pruebas-de-Integraci-n/blob/main/evidencias/mvn-clean-verify.log).

```text
--- Surefire (mvn test) -------------------------------------------------
RegistryWithMockTest            Tests run: 11, Failures: 0, Errors: 0, Skipped: 0
CertificadoServicePactTest      Tests run:  3, Failures: 0, Errors: 0, Skipped: 0
                                Tests run: 14, Failures: 0, Errors: 0, Skipped: 0

--- Failsafe (mvn verify) -----------------------------------------------
RegistryIT                      Tests run:  6, Failures: 0, Errors: 0, Skipped: 0
RegistryControllerIT            Tests run:  7, Failures: 0, Errors: 0, Skipped: 0
RegistraduriaProviderPactIT     Tests run:  3, Failures: 0, Errors: 0, Skipped: 0
RegistryRepositoryPostgresIT    Tests run:  5, Failures: 0, Errors: 0, Skipped: 5
                                Tests run: 21, Failures: 0, Errors: 0, Skipped: 5

BUILD SUCCESS
Total time: 32.289 s
```

Las 5 omitidas son las de Testcontainers: la máquina donde se generó esta
evidencia no tenía Docker corriendo. Ver [Testcontainers](06-Testcontainers).

---

## Por qué hay tres reportes y solo uno cuenta

JaCoCo mide la cobertura de cada suite por separado, en dos archivos `.exec`
distintos. Al principio de este trabajo eso dejaba dos reportes parciales y
ningún número global:

| Reporte | Qué mide | Cobertura |
|---------|----------|-----------|
| `target/site/jacoco/` | solo lo que tocan las unitarias | 43,3 % |
| `target/site/jacoco-it/` | solo lo que tocan los `*IT` | 72,2 % |

**Ninguno de los dos es la cobertura del proyecto**, y sumarlos no vale: las
dos suites se solapan —`Registry` la ejercitan ambas— así que una línea cubierta
por las dos se contaría dos veces y el número saldría inflado sin significar
nada.

La fusión hay que hacerla sobre los datos de ejecución, no sobre los
porcentajes. Se añadieron al `pom.xml` dos ejecuciones del plugin:

| Ejecución | Objetivo | Qué hace |
|-----------|----------|----------|
| `merge-exec` | `merge` | funde `jacoco.exec` + `jacoco-it.exec` → `jacoco-merged.exec` |
| `report-merged` | `report` | genera `target/site/jacoco-merged/index.html` |

```text
[INFO] --- jacoco:0.8.12:merge (merge-exec) @ registraduria ---
[INFO] Loading execution data file .../target/jacoco-it.exec
[INFO] Loading execution data file .../target/jacoco.exec
[INFO] Writing merged execution data to .../target/jacoco-merged.exec
[INFO] --- jacoco:0.8.12:report (report-merged) @ registraduria ---
```

Está registrado como [Defecto 07](https://github.com/EthianWhor/Taller---Pruebas-de-Integraci-n/blob/main/defectos.md).

**El reporte que se entrega es `target/site/jacoco-merged/index.html`.**

---

## Cobertura global

| Métrica | Valor | Exigido | |
|---------|-------|---------|---|
| Instrucciones | **91,1 %** (530/582) | ≥ 80 % | ✅ |
| Líneas | **89,6 %** | — | |
| Ramas | **70,8 %** | — | |

### Por paquete

| Paquete | Cobertura | Exigido | |
|---------|-----------|---------|---|
| `application.usecase` | **100 %** | ≥ 70 % | ✅ |
| `delivery.rest` | **89,8 %** | ≥ 70 % | ✅ |
| `certificados` | 100 % | — | |
| `config` | 100 % | — | |
| `domain.model` | 96,8 % | — | |
| `infrastructure.persistence` | 89,3 % | — | |
| `domain.model.rq` | 67,9 % | — | |
| `registry` (raíz) | 37,5 % | — | |

`Registry` —la clase donde vive toda la lógica de negocio— está al **100 %**, y
es donde más importa: es la que decide quién puede votar.

---

## Qué no se cubrió y por qué

Las 52 instrucciones que faltan, una por una.

### `PersonDTO` — 68 % (faltan 18)

**Son los `setters` que Jackson no usa y el constructor con argumentos.**
Jackson deserializa por el constructor vacío y asigna por reflexión, así que
varios `setters` nunca se invocan en tiempo de ejecución.

**Por qué no se cubre:** escribir pruebas que llamen a `setName(...)` para subir
un porcentaje sería medir el termómetro, no la fiebre. No verificarían ningún
comportamiento del sistema, solo que Java asigna campos.

**Lo que sí importa de esta clase —las restricciones `@NotBlank`— está cubierto
al 100 %** por `shouldReturnBadRequestWhenGenderIsMissing()`.

### `RegistryRepository` — 88 % (faltan 21)

**Son las ramas de error de JDBC:** el `rollback` cuando el `INSERT` falla, y
las rutas donde la conexión se cae.

**Por qué no se cubre:** provocarlas contra H2 exige apagar el motor en el
instante exacto. Contra PostgreSQL se cubren parcialmente con
`shouldRejectOversizedName()`, que **está entre las 5 omitidas por falta de
Docker**. Con Docker corriendo, esta cifra sube.

Es el ejemplo más claro de que *omitido no es probado*: el número de cobertura
que se entrega es conservador precisamente por eso.

### `RegistryExceptionHandler` — 75 % (faltan 5)

**Es `handlePersistence`**, el manejador que traduce `RegistryPersistenceException`
a `503 PERSISTENCE_ERROR`.

**Por qué no se cubre:** para provocarlo por HTTP haría falta que la base de
datos falle mientras la aplicación está levantada. Se podría forzar con un
`@MockBean` del repositorio, pero eso **dejaría de ser una prueba de caja
negra** — y el valor de `RegistryControllerIT` es justamente que no conoce
ninguna clase interna.

La lógica que lleva hasta ahí sí está probada:
`RegistryWithMockTest.shouldWrapPersistenceFailure()` verifica que `Registry`
traduce la `SQLException` a `RegistryPersistenceException`. Lo que no está
probado de punta a punta es el último salto, de la excepción al `503`.

**Es la brecha real de esta entrega.** La forma honesta de cerrarla sería una
prueba de sistema que apunte a una base de datos inexistente y compruebe el
`503`.

### `RegistryApplication` — 38 % (faltan 5)

**Es el `main`.** No se prueba: arrancar la JVM para verificar que `main` llama
a `SpringApplication.run` no verifica nada del sistema. Que la aplicación
arranca de verdad ya lo demuestran las pruebas de sistema, que la levantan
entera.

### `Person` — 91 % (faltan 3)

**Es `getGender()`**, que ninguna prueba consulta porque el género no participa
en ninguna regla de negocio: `Registry` nunca lo mira. La cobertura está
señalando, correctamente, que hay un campo que el dominio guarda y no usa.

---

## Cobertura de ramas: 70,8 %

Más baja que la de instrucciones, y por una razón identificable: las 7 ramas sin
cubrir están casi todas en `RegistryRepository`, en los caminos de error de JDBC
que necesitan Docker.

La cobertura de ramas es la métrica más exigente de las tres. Que sea más baja
que la de líneas es normal y esperable; que se sepa **exactamente qué ramas
faltan y por qué** es lo que la hace útil.

---

## Una advertencia sobre la métrica

**El 91 % no significa que el 91 % del sistema esté verificado.** Significa que
el 91 % de las instrucciones se *ejecutó* durante las pruebas. Una prueba que
llame a un método y no compruebe nada aporta cobertura y no aporta garantías.

El caso concreto de este proyecto: el
[Defecto 06](https://github.com/EthianWhor/Taller---Pruebas-de-Integraci-n/blob/main/defectos.md) —`gender` ausente
devolviendo `500`— vivía en `RegistryController.register`, un método que ya
tenía **100 % de cobertura** antes de encontrarlo. La línea
`Gender.valueOf(dto.getGender())` se ejecutaba en todas las pruebas. Lo que
faltaba no era cobertura: era un caso de prueba que nadie había pensado.

La cobertura sirve para lo contrario de lo que suele usarse: **no dice qué está
probado, dice qué seguro que no lo está**. Un 0 % es una certeza; un 91 % es una
invitación a mirar qué hay dentro.

---

## Archivos de evidencia

| Archivo | Contenido |
|---------|-----------|
| [`mvn-clean-verify.log`](https://github.com/EthianWhor/Taller---Pruebas-de-Integraci-n/blob/main/evidencias/mvn-clean-verify.log) | log completo de la build |
| [`resumen-ejecucion.txt`](https://github.com/EthianWhor/Taller---Pruebas-de-Integraci-n/blob/main/evidencias/resumen-ejecucion.txt) | solo las líneas de resultados |
| [`jacoco-global.csv`](https://github.com/EthianWhor/Taller---Pruebas-de-Integraci-n/blob/main/evidencias/jacoco-global.csv) | cobertura combinada, por clase |
| [`jacoco-unitarias.csv`](https://github.com/EthianWhor/Taller---Pruebas-de-Integraci-n/blob/main/evidencias/jacoco-unitarias.csv) | cobertura solo de Surefire |
| [`jacoco-integracion.csv`](https://github.com/EthianWhor/Taller---Pruebas-de-Integraci-n/blob/main/evidencias/jacoco-integracion.csv) | cobertura solo de Failsafe |
| [`respuestas-http.txt`](https://github.com/EthianWhor/Taller---Pruebas-de-Integraci-n/blob/main/evidencias/respuestas-http.txt) | 8 peticiones reales contra la app |
| [`certificados-registraduria.json`](https://github.com/EthianWhor/Taller---Pruebas-de-Integraci-n/blob/main/evidencias/certificados-registraduria.json) | el pacto generado |

> **Nota sobre las capturas:** el reporte combinado se genera en
> `registraduria/target/site/jacoco-merged/index.html`. Las capturas de esa
> página abierta en el navegador se adjuntan aquí mismo, en esta página del
> Wiki, arrastrándolas al editor.
