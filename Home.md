# Registraduría — Pruebas de Integración y Sistema

Wiki del taller de **Testing y Validación de Software (TYVS)**, Universidad de
La Sabana.

---

## El dominio

La **Registraduría** decide si una persona puede quedar inscrita como votante.
Es una decisión con una sola entrada y un solo veredicto, y esa simplicidad es
lo que la hace un buen banco de pruebas: el interés no está en la lógica, está
en *cuánto sistema real* atraviesa cada prueba.

Una persona llega con nombre, cédula, edad, género y si está viva. El sistema
responde con uno de seis veredictos:

| Veredicto | Cuándo |
|-----------|--------|
| `VALID` | quedó registrada |
| `INVALID` | la cédula no es un número positivo |
| `DEAD` | la persona figura como fallecida |
| `INVALID_AGE` | la edad es imposible (negativa o mayor que 120) |
| `UNDERAGE` | tiene menos de 18 años |
| `DUPLICATED` | esa cédula ya está registrada |

`INVALID_AGE` y `UNDERAGE` se parecen en el código y no se parecen en nada para
quien usa el sistema. A quien tiene 17 años se le dice *"espere a cumplir 18"*.
Un registro con edad `-1` significa que **alguien capturó mal el dato**. Darle
el primer mensaje al segundo caso es darle un consejo inútil. Esa distinción
está detrás de varias decisiones de diseño de las pruebas.

---

## Propósito del sistema

El proyecto existe para practicar la frontera de cada técnica de prueba. La
misma operación —`registerVoter`— se prueba de cinco maneras distintas, y cada
una ejecuta una porción diferente del sistema real:

| Técnica | Qué ejecuta de verdad | Qué queda reemplazado |
|---------|-----------------------|-----------------------|
| Mockito | solo el caso de uso | todo el resto |
| H2 | caso de uso + repositorio + SQL | el motor de base de datos |
| Testcontainers | todo lo anterior, con PostgreSQL real | nada por debajo del repositorio |
| HTTP | la aplicación entera, por su interfaz pública | nada |
| Pact | el contrato entre dos servicios | el otro servicio |

Ninguna sustituye a las demás. La página [Tipos de pruebas](01-Tipos-de-pruebas)
explica qué defecto atrapa cada una y, lo más útil, cuál se le escapa.

---

## Índice

| Página | Contenido |
|--------|-----------|
| [1. Tipos de pruebas](01-Tipos-de-pruebas) | Unitarias, integración y sistema: la diferencia real |
| [2. Arquitectura limpia](02-Arquitectura-limpia) | Las cuatro capas y por qué facilitan las pruebas |
| [3. Pruebas de integración (H2)](03-Pruebas-de-integracion-H2) | `Registry` + `RegistryRepository` contra base de datos |
| [4. Pruebas con Mockito](04-Pruebas-con-Mockito) | `when`, `verify`, `never` y qué demuestra cada uno |
| [5. Pruebas de sistema (HTTP)](05-Pruebas-de-sistema-HTTP) | La aplicación completa como caja negra |
| [6. Testcontainers](06-Testcontainers) | PostgreSQL real y la divergencia con H2 |
| [7. Contract testing (Pact)](07-Contract-testing-Pact) | El contrato entre `certificados` y `registraduria` |
| [8. Resultados y cobertura](08-Resultados-y-cobertura) | JaCoCo, qué no se cubrió y por qué |
| [9. Conclusiones técnicas](09-Conclusiones-tecnicas) | Aprendizajes y limitaciones |
| [10. Reflexión final](10-Reflexion-final) | Las cuatro preguntas del taller |

Documentos complementarios en el repositorio:
[matriz de pruebas](https://github.com/EthianWhor/Taller---Pruebas-de-Integraci-n/blob/main/matriz_pruebas.md) ·
[registro de defectos](https://github.com/EthianWhor/Taller---Pruebas-de-Integraci-n/blob/main/defectos.md)

---

## Cómo ejecutar

```bash
cd registraduria
mvn clean verify
```

Requisitos: **JDK 17** y **Maven 3.9+**.

Docker Desktop es opcional. Si no está corriendo, las 5 pruebas de
`RegistryRepositoryPostgresIT` se marcan como omitidas y la build sigue en
verde; con Docker se ejecutan y suben la cobertura.

> `mvn test` **no** ejecuta las pruebas de integración. Solo corre los
> `*Test.java` vía Surefire. Los `*IT.java` los ejecuta Failsafe en `verify`.
> Verificar el trabajo con `mvn test` da `BUILD SUCCESS` sin haber probado
> ninguna integración.

---

## Estado actual

```text
Surefire  (mvn test)    Tests run: 14, Failures: 0, Errors: 0, Skipped: 0
Failsafe  (mvn verify)  Tests run: 21, Failures: 0, Errors: 0, Skipped: 5
BUILD SUCCESS
```

| Métrica | Valor | Exigido |
|---------|-------|---------|
| Cobertura global de instrucciones | **91,1 %** | ≥ 80 % |
| Paquete `application` | **100 %** | ≥ 70 % |
| Paquete `delivery` | **89,8 %** | ≥ 70 % |

---

## Integrante

| Nombre | ID | Correo institucional | GitHub |
|--------|----|----------------------|--------|
| Ethian White | 352225 | `ethianwhor@unisabana.edu.co` | `ethianwhor` |

Universidad de La Sabana — Testing y Validación de Software (TYVS).
