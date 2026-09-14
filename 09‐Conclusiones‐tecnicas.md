# 9. Conclusiones técnicas

---

## Lo que cada técnica aportó, y lo que dejó fuera

| Técnica | Encontró / puede encontrar | Es ciega a |
|---------|----------------------------|------------|
| Mockito | lógica de negocio, colaboraciones, fallos de infraestructura simulados | si el SQL está mal; si el JSON entra mal |
| H2 | que los datos se persisten y que los rechazos no dejan rastro | el dialecto real; los tipos de PostgreSQL |
| Testcontainers | dialecto SQL, restricciones y tipos reales | todo lo que pase por encima del repositorio |
| HTTP (sistema) | códigos de estado, serialización, campos ausentes | qué espera de nosotros otro servicio |
| Pact | rupturas de contrato entre servicios | la lógica interna de cualquiera de los dos |

Cada fila de la columna derecha es la razón de existir de otra fila. Es la
lección central del taller: **no hay una técnica que sustituya a las demás**, y
la pregunta útil ante cualquier prueba no es *"¿pasa?"* sino *"¿qué clase de
defecto podría ver esto?"*.

---

## Tres defectos, tres formas de encontrarlos

Los tres hallazgos de esta iteración aparecieron por caminos distintos, y el
contraste es instructivo.

**El [Defecto 06](https://github.com/EthianWhor/Taller---Pruebas-de-Integraci-n/blob/main/defectos.md)** —`gender` ausente
devolviendo `500`— lo encontró **una prueba escrita a propósito para un caso que
nadie había mirado**. Ninguna prueba existente podía verlo: todas construían el
objeto desde Java, donde el campo siempre está.

**El [Defecto 07](https://github.com/EthianWhor/Taller---Pruebas-de-Integraci-n/blob/main/defectos.md)** —la cobertura
global no era medible— no lo encontró ninguna prueba, sino **intentar cumplir el
requisito**. Al ir a leer el número global, resultó que no existía: había dos
reportes parciales que nadie había fundido.

**El [Defecto 08](https://github.com/EthianWhor/Taller---Pruebas-de-Integraci-n/blob/main/defectos.md)** —tres de los
cinco casos mínimos sin probar contra base de datos— salió de **contrastar la
suite con el enunciado, caso por caso**.

Ninguno de los tres habría aparecido ejecutando `mvn verify` y viendo verde.

---

## Una build en verde dice menos de lo que parece

Es la conclusión que más se repitió, en tres formas distintas:

**`mvn test` da `BUILD SUCCESS` sin ejecutar una sola prueba de integración.**
Los `*IT` los corre Failsafe en `verify`. Verificar el trabajo con `test` es
verificar la mitad del trabajo.

**Excluir `junit-vintage-engine` deja `Tests run: 0` y la build en verde.** Nada
falla; simplemente no se prueba nada. El único síntoma es un número que nadie
mira.

**Testcontainers omite sus pruebas si no hay Docker, y la build sigue en
verde.** Es cómodo para un taller y peligroso como costumbre: *omitido no es
probado*. En un pipeline real, la ausencia de Docker debería fallar.

De los tres sale un hábito concreto: **leer el número de pruebas ejecutadas y de
omitidas, no solo el color**.

---

## La cobertura mide lo contrario de lo que parece

El 91 % global de este proyecto es un buen número y hay que saber qué significa:
que el 91 % de las instrucciones **se ejecutó** durante las pruebas. No que esté
verificado.

La prueba está en el propio proyecto. El Defecto 06 vivía en
`RegistryController.register`, un método con **100 % de cobertura** antes de
encontrarlo. La línea `Gender.valueOf(dto.getGender())` se ejecutaba en todas
las pruebas. Lo que faltaba no era cobertura: era un caso que nadie había
pensado.

**La cobertura no dice qué está probado; dice qué seguro que no lo está.** Un
0 % es una certeza. Un 91 % es una invitación a mirar qué hay dentro.

---

## Lo que el diseño le hizo fácil a las pruebas

Una línea explica buena parte del taller:

```java
public Registry(RegistryRepositoryPort repo) { this.repo = repo; }
```

Recibir el puerto en vez de construirlo es lo que permite pasarle un mock, H2 o
PostgreSQL sin tocar una línea de producción. Si `Registry` hiciera
`new RegistryRepository(...)`, no habría pruebas unitarias en este proyecto —
todas necesitarían base de datos.

Lo mismo vale para la URL configurable (`@Value("${registry.jdbc-url:...}")`):
es lo que deja que cada clase de prueba tenga su propia base y no herede la
basura de las demás.

**El diseño no facilita las pruebas por accidente.** Las dos decisiones que más
las facilitaron —inyección por constructor y configuración externa— son las
mismas que hacen el código más flexible en producción.

---

## Limitaciones detectadas

Cosas que quedan cortas en esta entrega, dichas sin adornos:

**El `503` no está probado de punta a punta.** `handlePersistence` es la parte
sin cubrir de `RegistryExceptionHandler`. La lógica que lleva hasta él sí está
probada con mock, pero el salto final —de `RegistryPersistenceException` al
código HTTP— no lo verifica ninguna prueba. Se cerraría con una prueba de
sistema apuntando a una base de datos inexistente.

**Las pruebas de Testcontainers se omiten sin Docker.** Las cifras de cobertura
que se entregan son, por tanto, conservadoras: con Docker suben. Pero también
significa que la evidencia entregada **no incluye** una ejecución real contra
PostgreSQL.

**El pacto se lee de una carpeta local.** Con `@PactFolder("target/pacts")` los
dos lados tienen que vivir en el mismo repositorio, lo que elimina buena parte
de la gracia: en un escenario real el consumidor es otro equipo y el pacto viaja
por un **Pact Broker**.

**No hay pipeline de CI.** El taller lo marca como opcional y no se implementó.
Con `mvn verify` funcionando de punta a punta, un workflow de GitHub Actions
sería directo — y es lo que convertiría todo lo anterior en una red de
seguridad de verdad, que corre sola en cada commit en vez de cuando alguien se
acuerda.

**La cobertura de ramas (70,8 %) va por detrás de la de líneas (89,6 %).** Las
ramas que faltan son los caminos de error de JDBC. Es la métrica más exigente y
la que señala con más precisión dónde está el riesgo que queda.
