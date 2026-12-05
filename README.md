
# Sistema de Préstamos

## Miembros

| Integrante | Nombre | Documento |
|---|---|---|
| Integrante 1 | Oscar Daniel Aguas Quiroz | 1102577572 |
| Integrante 2 | Juan Diego Mendoza Torres | 1029720696 |
| Integrante 3 | Sergio Tovar Vasquez | 1027280991 |
| Integrante 4 | Pablo Andres Niño Barreto | 1052382006 |

---

**Laboratorio 6: Testing — Ingeniería de Software II, UNAL, 2026-II.**

Proyecto Maven con Java 17 para el dominio de préstamo de equipos.

[![CI](https://github.com/PninoB2005/Prestamos--grupo-3-/actions/workflows/ci.yml/badge.svg)](https://github.com/PninoB2005/Prestamos--grupo-3-/actions/workflows/ci.yml)

---

# Integración continua (CI) — Laboratorio 7

Se implementó un pipeline de integración continua utilizando **GitHub Actions**, con el objetivo de automatizar la compilación y ejecución de las pruebas del proyecto cada vez que se realizan cambios en el repositorio.

Para esta actividad se tomó como base el proyecto desarrollado en el Laboratorio 6, conservando su código fuente y estructura. Posteriormente, se trasladó al repositorio correspondiente al Laboratorio 7, donde se configuró el proceso de integración continua.

## Configuración del pipeline

El workflow se encuentra en `.github/workflows/ci.yml` y tiene las siguientes características:

| Elemento | Configuración |
|---|---|
| Plataforma | GitHub Actions |
| Sistema operativo | Ubuntu Latest |
| Versión de Java | Java 17 |
| Distribución de Java | Eclipse Temurin |
| Herramienta de construcción | Maven |
| Caché | Dependencias Maven |
| Comando de ejecución | `mvn -B verify` |
| Eventos | Push a `main` y Pull Requests |

## Archivo de configuración ci.yml

La configuración implementada es la siguiente:

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v7

      - name: Set up JDK 17
        uses: actions/setup-java@v6
        with:
          distribution: temurin
          java-version: '17'
          cache: maven

      - name: Verify project
        run: mvn -B verify
```

## Etapas del pipeline

El pipeline ejecuta automáticamente los siguientes pasos:

1. **Set up job:** prepara el entorno de ejecución proporcionado por GitHub Actions.
2. **Descargar repositorio:** obtiene el código fuente del repositorio mediante `actions/checkout`.
3. **Configurar Java 17:** instala y configura Java 17 utilizando Eclipse Temurin y `actions/setup-java`.
4. **Ejecutar pruebas:** ejecuta `mvn -B verify`, que compila el proyecto, ejecuta las pruebas automatizadas y verifica el proceso de construcción.
5. **Post Configurar Java 17:** realiza las tareas posteriores a la configuración de Java, incluyendo el almacenamiento de la caché.
6. **Post Descargar repositorio:** ejecuta las tareas de limpieza posteriores a la descarga del repositorio.
7. **Complete job:** finaliza la ejecución del trabajo.

## Resultados de integración continua

La primera ejecución del pipeline se realizó correctamente después de incorporar el archivo `ci.yml` al repositorio.

Los resultados obtenidos fueron:

| Indicador | Resultado |
|---|---:|
| Pruebas ejecutadas | 23 |
| Fallos | 0 |
| Errores | 0 |
| Pruebas omitidas | 0 |
| Estado de construcción | BUILD SUCCESS |
| Estado del pipeline | Exitoso |

La ejecución satisfactoria confirma que el proyecto puede compilarse y superar sus pruebas automatizadas en el entorno independiente proporcionado por GitHub Actions.

## Diferencias entre la ejecución local y el runner

La ejecución de las pruebas en el entorno local se realiza sobre el computador del desarrollador, que puede tener configuraciones, dependencias, variables de entorno y archivos adicionales que facilitan la ejecución del proyecto.

Por otra parte, GitHub Actions ejecuta las pruebas en un runner, que proporciona un entorno limpio y aislado, donde se descarga el repositorio y se configura Java 17 junto con Maven. Esto permite comprobar que el proyecto puede compilarse y ejecutarse sin depender de configuraciones particulares del equipo de desarrollo.

El runner permite detectar problemas que podrían pasar desapercibidos localmente, entre ellos:

1. **Archivos no versionados:** el proyecto puede funcionar localmente gracias a archivos que existen en el computador, pero que no fueron agregados al repositorio.
2. **Dependencias o configuraciones locales:** pueden existir librerías, herramientas o variables de entorno instaladas únicamente en el equipo del desarrollador.
3. **Diferencias entre sistemas operativos:** Linux distingue entre mayúsculas y minúsculas en los nombres de archivos, lo que puede ocasionar errores que no aparecen en Windows.
4. **Diferencias de versiones:** el proyecto puede funcionar con una versión de Java instalada localmente, pero fallar cuando se ejecuta con la versión configurada en el runner.

Por lo tanto, GitHub Actions permite verificar la reproducibilidad del proyecto y garantizar que las pruebas se ejecuten correctamente en un entorno independiente del computador del desarrollador.

### Comparación entre la ejecución local y GitHub Actions

Las pruebas se ejecutan tanto en el entorno local de desarrollo como en el runner proporcionado por GitHub Actions.

| Aspecto | Ejecución local | GitHub Actions |
|---|---|---|
| Sistema operativo | Windows 11 | Ubuntu Latest |
| Entorno | Equipo del desarrollador | Máquina virtual administrada por GitHub |
| Java | Java 17 instalado localmente | Java 17 mediante Eclipse Temurin |
| Maven | Instalación local | Entorno de ejecución del runner |
| Ejecución | Manual desde la terminal | Automática mediante eventos del repositorio |
| Dependencias | Descargadas y almacenadas localmente | Gestionadas mediante Maven y caché |
| Resultado | Depende de la ejecución del desarrollador | Queda registrado en GitHub Actions |

Aunque los entornos de ejecución son diferentes, ambos utilizan el mismo comando:

```bash
mvn -B verify
```

La ejecución local permite al desarrollador comprobar los cambios durante el proceso de desarrollo antes de subirlos al repositorio. Por otra parte, GitHub Actions permite verificar automáticamente que el proyecto continúe compilando y que las pruebas se ejecuten correctamente en un entorno independiente.

El uso de un runner con Ubuntu permite comprobar que el proyecto no dependa exclusivamente de la configuración particular del equipo del desarrollador. Además, el resultado de cada ejecución queda registrado en GitHub, facilitando el seguimiento de la calidad del software.

La insignia ubicada al inicio del README permite consultar visualmente el estado del último pipeline ejecutado.

---

# Stack

| Pieza requerida | Herramienta | Función |
|---|---|---|
| Framework de pruebas | JUnit 5 (5.11.4) y Maven Surefire (3.5.2) | Ejecutar pruebas y reportar resultados. |
| Dobles de prueba | Mockito (5.14.2) | Configurar mocks y verificar interacciones. |
| Cliente HTTP y JSON | `java.net.http.HttpClient` (JDK 17) y Jackson Databind (2.18.2) | Realizar peticiones y convertir respuestas JSON. |
| Servidor HTTP de prueba | MockWebServer (4.12.0) | Responder peticiones HTTP reales en un servidor local de prueba. |
| Cobertura | JaCoCo (0.8.12) | Medir ejecución de líneas y ramas y generar un informe HTML. |

# Requisitos y ejecución

Instalar JDK 17 y Maven 3.9.x; comprobar `java -version` y `mvn -version`.

La primera ejecución requiere acceso a Maven Central para descargar dependencias.

Ejecutar desde la raíz del proyecto:

```sh
mvn test
mvn -Dtest=PrestamoTest test
mvn clean verify
```

El segundo comando se utiliza una vez incorporadas las pruebas de `Prestamo`.

Surefire genera informes en `target/surefire-reports/`.

JaCoCo genera el informe HTML en `target/site/jacoco/index.html` durante `verify`.

# Organización

- `src/main/java/domain`: reglas de negocio y contratos.
- `src/main/java/data`: adaptadores de infraestructura.
- `src/test/java`: pruebas automatizadas.

El dominio no depende de bases de datos, red ni frameworks.

---

# Parte 1 - Pruebas unitarias del dominio

Esta parte se enfoca en verificar las reglas de negocio del agregado `Prestamo` mediante pruebas unitarias, sin depender de conexiones de red, bases de datos ni frameworks externos.

## Entidad Prestamo

Se implementó la entidad `Prestamo`, que representa una solicitud de préstamo de equipos y contiene los siguientes atributos:

- `id`: identificador del préstamo.
- `estudianteId`: identificador del estudiante.
- `equipoId`: identificador del equipo.
- `estado`: estado actual del préstamo.
- `fechaLimite`: fecha límite de devolución.
- `renovaciones`: cantidad de renovaciones realizadas.

## Estados del préstamo

Se implementó el enumerado `EstadoPrestamo` con los siguientes estados:

- `PENDIENTE`
- `APROBADO`
- `DEVUELTO`

## Reglas de negocio

| Operación | Condición | Comportamiento |
|---|---|---|
| `aprobar(hoy)` | El préstamo está pendiente. | Cambia el estado a aprobado y establece una fecha límite de siete días. |
| `renovar()` | El préstamo está aprobado y no ha sido renovado. | Extiende la fecha límite siete días e incrementa el contador de renovaciones. |
| `devolver()` | El préstamo está aprobado. | Cambia el estado a devuelto. |

Se implementaron siete escenarios de prueba para verificar los comportamientos correctos y los errores correspondientes a cada operación.

Las pruebas utilizan la estructura AAA:

- Arrange: preparación del escenario.
- Act: ejecución de la operación.
- Assert: verificación del resultado.

También se realizó una modificación intencional de una regla de negocio para comprobar que las pruebas detectaran el error, restaurando posteriormente la implementación original.

# Parte 2 - Desarrollo guiado por pruebas (TDD)

Esta parte consiste en implementar la clase `CalculadoraMulta` utilizando la metodología Test-Driven Development (TDD).

Se trabaja mediante tres etapas:

1. **Rojo:** escribir una prueba que inicialmente falle.
2. **Verde:** implementar el código mínimo necesario para superar la prueba.
3. **Refactor:** mejorar la implementación manteniendo todas las pruebas aprobadas.

## Reglas de cálculo

La operación `calcular(fechaLimite, fechaDevolucion, esMonitor)` determina el valor de la multa de acuerdo con las siguientes reglas:

| Condición | Resultado |
|---|---|
| Devolución en la fecha límite o antes | $0 |
| Cada día de retraso | $2.000 |
| Multa máxima | $50.000 |
| Estudiante monitor | Paga la mitad de la multa después de aplicar el tope. |

## Ciclos de TDD

Se desarrollaron cuatro ciclos de implementación, incorporando progresivamente cada regla de negocio.

Se verificaron los siguientes escenarios:

- Devolución antes de la fecha límite.
- Devolución exactamente en la fecha límite.
- Un día de retraso.
- Veinticinco días de retraso.
- Cuarenta días de retraso.
- Estudiante monitor con tres días de retraso.

Se utilizaron operaciones de fechas de Java para calcular los días de retraso y constantes para evitar números mágicos en la implementación.

# Parte 3 - Dobles de prueba

Esta parte tiene como objetivo verificar el comportamiento del caso de uso `SolicitarPrestamo` sin depender de una base de datos real ni de servicios externos.

Para ello, se definieron tres contratos mediante interfaces:

| Contrato | Operación | Responsabilidad |
|---|---|---|
| `DisponibilidadEquipos` | `estaDisponible(equipoId)` | Consultar la disponibilidad de un equipo. |
| `PrestamoRepository` | `siguienteId()` y `guardar(prestamo)` | Obtener identificadores y almacenar préstamos. |
| `Notificador` | `notificar(estudianteId, mensaje)` | Enviar notificaciones al estudiante. |

También se implementó la excepción `EquipoNoDisponible`.

## Caso de uso SolicitarPrestamo

El caso de uso recibe sus dependencias mediante inyección por constructor.

Su funcionamiento consiste en:

1. Consultar si el equipo está disponible.
2. Si no está disponible, lanzar `EquipoNoDisponible`.
3. Obtener un identificador mediante el repositorio.
4. Crear el préstamo.
5. Guardar el préstamo en el repositorio.
6. Notificar al estudiante.
7. Retornar el préstamo creado.

## Escenarios de prueba

Se implementaron tres pruebas utilizando Mockito:

- **Equipo disponible:** verifica que el préstamo se cree, se almacene y se envíe la notificación correspondiente.
- **Equipo no disponible:** verifica que se lance la excepción y que no se guarde ni notifique el préstamo.
- **Fallo al guardar:** verifica que el error del repositorio se propague y que no se envíe la notificación.

Estas pruebas permiten comprobar tanto los resultados como las interacciones entre los componentes del caso de uso.

# Parte 4 - Pruebas de integración HTTP

Esta parte se enfoca en verificar la integración entre el cliente HTTP, la conversión de JSON, el adaptador y un servidor HTTP local de prueba.

## Adaptador HTTP

Se implementó la clase `DisponibilidadEquiposHttp`, que implementa el contrato `DisponibilidadEquipos` y permite consultar la disponibilidad de los equipos mediante una API REST.

El adaptador recibe la URL base mediante su constructor, permitiendo utilizar diferentes direcciones para el servicio y el servidor de pruebas.

Se utilizaron las siguientes herramientas:

- `HttpClient`: cliente HTTP incluido en Java 17 para realizar las solicitudes.
- Jackson: biblioteca para procesar y deserializar las respuestas JSON.
- MockWebServer: servidor HTTP local para simular las respuestas del servicio.

## Petición HTTP

El adaptador realiza una solicitud GET con la siguiente estructura:

```http
GET <urlBase>/api/v1/equipos/<id>
```

Ejemplo de respuesta JSON:

```json
{
  "id": 12,
  "nombre": "Portatil",
  "estado": "disponible"
}
```

## Manejo de respuestas HTTP

| Respuesta | Comportamiento |
|---|---|
| HTTP 200 con estado disponible | Retorna `true`. |
| HTTP 200 con cualquier otro estado | Retorna `false`. |
| HTTP 404 | Retorna `false`. |
| Otro código HTTP | Lanza `ServicioNoDisponible` con el código correspondiente. |
| Error de red | Lanza `ServicioNoDisponible` con el mensaje del error. |

## Pruebas de integración HTTP

Se implementaron cuatro escenarios utilizando MockWebServer:

1. **Equipo disponible:** verifica que el adaptador retorne `true`, utilice el método GET y construya correctamente la ruta `/api/v1/equipos/12`.
2. **Equipo prestado:** verifica que una respuesta HTTP 200 con estado `prestado` retorne `false`.
3. **Equipo inexistente:** verifica que una respuesta HTTP 404 retorne `false`.
4. **Error del servidor:** verifica que una respuesta HTTP 500 genere `ServicioNoDisponible` con el mensaje `HTTP 500`.

## Integración de extremo a extremo

Se implementó una prueba que integra los siguientes componentes:

- `SolicitarPrestamo`: caso de uso real.
- `DisponibilidadEquiposHttp`: adaptador HTTP real.
- `MockWebServer`: servidor HTTP local de pruebas.
- `PrestamoRepositoryEnMemoria`: implementación fake del repositorio.
- `Notificador`: mock utilizado para verificar las notificaciones.

La prueba verifica que, cuando el servicio HTTP indica que el equipo está disponible, se crea el préstamo y queda almacenado correctamente en el repositorio en memoria.

## Fake del repositorio

Se implementó `PrestamoRepositoryEnMemoria`, que utiliza una lista para almacenar los préstamos y un contador para generar identificadores consecutivos.

Esto permite comprobar el almacenamiento real de los préstamos durante las pruebas sin utilizar una base de datos.

# Parte 5 - Cobertura y calidad de las pruebas

Esta parte busca evaluar qué proporción del código está siendo ejecutada por las pruebas y comprobar si estas son capaces de detectar errores introducidos intencionalmente.

## Medición de cobertura

Se utiliza JaCoCo para generar informes de cobertura de líneas y ramas del proyecto.

Las actividades contempladas son:

1. Ejecutar todas las pruebas utilizando la herramienta de cobertura.
2. Revisar los porcentajes de cobertura de los paquetes `domain` y `data`.
3. Identificar las líneas de código que no están siendo ejecutadas.
4. Agregar pruebas adicionales cuando sea necesario.
5. Generar el reporte HTML de cobertura.

Las metas establecidas por el laboratorio son:

- Al menos 90 % de cobertura de líneas en `domain`.
- Al menos 80 % de cobertura de líneas en `data`.

## Pruebas de mutación manual

Se deben realizar modificaciones intencionales en el código para comprobar si las pruebas detectan los errores.

Los mutantes establecidos son:

- Modificar la condición de renovaciones de `renovaciones < 1` a `renovaciones < 2`.
- Cambiar el límite máximo de la multa de $50.000 a $60.000.
- Cambiar la condición de respuesta HTTP 404 a HTTP 400.

Después de cada modificación se ejecutan las pruebas y se registra si el mutante fue detectado o sobrevivió. Finalmente, se restaura el código original.

## Resultados de cobertura

Tras ejecutar `mvn clean verify`, JaCoCo reportó la siguiente cobertura de líneas:

| Paquete | Cobertura de líneas | Meta | Cumple |
|---|---|---|---|
| `domain` | 100 % | ≥ 90 % | Sí |
| `data` | 89 % | ≥ 80 % | Sí |
| Total | 96 % | — | — |

Las 23 pruebas se ejecutan sin fallos ni errores.

Durante la medición se identificó que el constructor `ServicioNoDisponible(String, Throwable)`, utilizado cuando falla el procesamiento de la respuesta, no estaba siendo ejercitado. Para cubrir ese camino se agregó la prueba `DataAdditionalTest`, que simula una respuesta HTTP 200 con un cuerpo JSON inválido y comprueba que se lance `ServicioNoDisponible` conservando la causa original. Con esta prueba la cobertura del paquete `data` pasó de 75 % a 89 %, superando el mínimo exigido.

## Resultados de la mutación

Cada mutante se aplica de manera individual y se ejecutan las pruebas correspondientes para comprobar si la modificación es detectada.

| Mutante | Modificación | Resultado |
|---|---|---|
| Mutante 1 | Cambiar `renovaciones < 1` por `renovaciones < 2`. | Pendiente de documentar. |
| Mutante 2 | Cambiar el límite máximo de la multa de $50.000 a $60.000. | Pendiente de documentar. |
| Mutante 3 | Cambiar la condición HTTP 404 por HTTP 400. | Pendiente de documentar. |

Una vez finalizadas las pruebas de mutación, se deben registrar los resultados obtenidos y restaurar la implementación original.

---

# Parte 3(c) - Umbral de cobertura como puerta de calidad

Se configuró un umbral mínimo de cobertura que hace **fallar la construcción** si la cobertura de líneas del proyecto baja del 80 %. La verificación se integró en el plugin JaCoCo mediante la meta `check`, ligada a la fase `verify` del ciclo de Maven:

```xml
<execution>
    <id>check</id>
    <phase>verify</phase>
    <goals><goal>check</goal></goals>
    <configuration>
        <rules>
            <rule>
                <element>BUNDLE</element>
                <limits>
                    <limit>
                        <counter>LINE</counter>
                        <value>COVEREDRATIO</value>
                        <minimum>0.80</minimum>
                    </limit>
                </limits>
            </rule>
        </rules>
    </configuration>
</execution>
```

Dado que la verificación ocurre en la fase `verify`, el comando del pipeline `mvn -B verify` ejecuta las pruebas, genera el reporte de cobertura y aplica la puerta de calidad en una sola invocación. Si la cobertura de líneas cae por debajo del 80 %, Maven termina con `BUILD FAILURE` y el pipeline queda en rojo.

La cobertura actual del proyecto (96 % de líneas en total) supera ampliamente el umbral, por lo que la construcción finaliza con `All coverage checks have been met` y `BUILD SUCCESS`.

---

# Parte 3(d) - Reporte de cobertura como artefacto

Al final del job `test` se publican los reportes generados durante la construcción como artefacto descargable desde la página de la ejecución. Se incluyen el reporte HTML de cobertura de JaCoCo (`target/site/jacoco`) y los reportes de pruebas de Surefire (`target/surefire-reports`):

```yaml
- name: Subir reportes (pruebas y cobertura)
  if: always()
  uses: actions/upload-artifact@v7
  with:
    name: reportes-${{ matrix.java }}
    path: |
      target/site/jacoco/
      target/surefire-reports/
```

La cláusula `if: always()` garantiza que los reportes se suban incluso cuando las pruebas fallan. El reporte de cobertura se abre desde `jacoco/index.html` tras descargar el artefacto.

---

# Parte 4 - Pipeline de varias etapas

El workflow `ci.yml` se reescribió con dos jobs encadenados:

| Job | Descripción |
|---|---|
| `test` | Ejecuta `mvn -B verify` (pruebas + puerta de cobertura) sobre una **matriz** de Java 17 y 21, y publica los reportes como artefacto. |
| `build` | Depende de `test` (`needs: test`), empaqueta la aplicación con `mvn -B package` y publica el `.jar` como artefacto `aplicacion`. |

La matriz de versiones (`17` y `21`) permite comprobar que el proyecto compila y pasa las pruebas en más de una versión de Java. El paso `java -version` deja visible en el log la versión utilizada en cada variante de la matriz. El job `build` solo se ejecuta si todas las variantes de `test` terminan en verde, reflejando la dependencia entre etapas.

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        java: ['17', '21']
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-java@v6
        with:
          distribution: temurin
          java-version: ${{ matrix.java }}
          cache: maven
      - run: java -version
      - run: mvn -B verify
      - if: always()
        uses: actions/upload-artifact@v7
        with:
          name: reportes-${{ matrix.java }}
          path: |
            target/site/jacoco/
            target/surefire-reports/

  build:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-java@v6
        with:
          distribution: temurin
          java-version: '21'
          cache: maven
      - run: mvn -B package -DskipTests
      - uses: actions/upload-artifact@v7
        with:
          name: aplicacion
          path: target/*.jar
```

---

# Repositorio

**GitHub:** https://github.com/PninoB2005/Prestamos--grupo-3-

**Ingeniería de Software II**

**Universidad Nacional de Colombia**

**Laboratorio 7 — CI/CD con GitHub Actions**
