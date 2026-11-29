# Práctica 4 - Calidad del código con SonarCloud

**Alumna:** Sofía (Sofia-PL) - **Grupo:** GB05 - **Asignatura:** Gestión de Proyectos Software

| | |
|---|---|
| Repositorio (fork público) | https://github.com/Sofia-PL/GB05-cinASEE-Sofia |
| Proyecto SonarCloud | https://sonarcloud.io/project/overview?id=Sofia-PL_GB05-cinASEE-Sofia |
| Repositorio original del grupo | https://github.com/Gwen-p/CinAsee |
| Componente(s) analizado(s) | Proyecto completo (5 microservicios Spring Boot + frontend-ui React). Incidencias resueltas en `frontend-ui` y en el workflow de CI |

---

## 1. Preparación

- Comprobación previa en local con **Java 21** (versión de los `pom.xml` y de los Dockerfiles): los 5 componentes pasan `mvn clean verify` (35 + 132 + 70 + 59 + 14 tests), `frontend-ui` compila (`npm ci && npm run build`, `npm run lint` sin avisos) y `docker compose build` construye las 7 imágenes.
- Fork del repositorio del grupo en mi cuenta: `Sofia-PL/GB05-cinASEE-Sofia`, **público**, solo rama `main`.
- GitHub Actions activado en el fork.

![Fork público de Gwen-p/CinAsee](images/01_fork.png)

## 2. Conexión con SonarCloud

1. Login en SonarCloud con GitHub e importación de la organización **`sofia-pl`** (plan Free), dando acceso a la SonarQube Cloud GitHub App **solo** al fork.
2. Importación del proyecto **`Sofia-PL_GB05-cinASEE-Sofia`**.
3. **Automatic Analysis desactivado** (Administration → Analysis Method) y análisis con **GitHub Actions**.
4. Token guardado como secreto **`SONAR_TOKEN`** del repositorio (Settings - Secrets and variables - Actions). Nunca se escribe en el código.

![Analysis Method: análisis automático desactivado, análisis por CI](images/02_analysis-method.png)

### Configuración

**Elección de la opción de configuración (paso 6 de la guía).** El repositorio contiene 5 microservicios Maven independientes (cada uno con su `pom.xml`, sin un `pom.xml` padre en la raíz) y un frontend React. Con la opción Maven (`pom.xml`) habría que configurar y analizar cada microservicio por separado y el frontend quedaría fuera. Por eso se usa la **opción C** (`sonar-project.properties` en la raíz con el scanner genérico), que analiza todo el repositorio en un único proyecto de SonarCloud. Para el código Java se compila cada componente con Maven en el workflow y se indica `sonar.java.binaries`, como indica la guía para Java analizado con el scanner genérico. Por eso no se modifica ningún `pom.xml`.

`sonar-project.properties` (raíz del repositorio), **configuración inicial** (commit `0c8a531`):

```properties
sonar.organization=sofia-pl
sonar.projectKey=Sofia-PL_GB05-cinASEE-Sofia
sonar.projectName=GB05-cinASEE-Sofia
sonar.sources=.
sonar.exclusions=**/node_modules/**,**/dist/**,**/build/**,**/target/**
sonar.java.binaries=**/target/classes
sonar.sourceEncoding=UTF-8
```

En la PR #2 se añadieron los tests del frontend y el envío de la cobertura, así que la **configuración final** queda:

```properties
sonar.organization=sofia-pl
sonar.projectKey=Sofia-PL_GB05-cinASEE-Sofia
sonar.projectName=GB05-cinASEE-Sofia
sonar.sources=.
sonar.tests=frontend-ui/tests
sonar.exclusions=**/node_modules/**,**/dist/**,**/build/**,**/target/**,frontend-ui/tests/**,**/coverage/**
sonar.java.binaries=**/target/classes
sonar.javascript.lcov.reportPaths=frontend-ui/coverage/lcov.info
sonar.sourceEncoding=UTF-8
```

`.github/workflows/sonar.yml`: se ejecuta en cada push a `main`, en cada Pull Request y manualmente (`workflow_dispatch`). Pasos (versión final): checkout con historial completo (`fetch-depth: 0`) - Java 21 (Temurin) - compilación de cada `componente*/` con Maven (necesaria porque el scanner genérico necesita `sonar.java.binaries`) - Node 22 - tests del frontend con cobertura (`npm ci --ignore-scripts` y `npm run test:coverage`, desde la PR #2) - borrado de `frontend-ui/node_modules` para analizar en las mismas condiciones que la línea base (desde la PR #6) - `SonarSource/sonarqube-scan-action` con `SONAR_TOKEN`. Todas las acciones están fijadas a su SHA completo (PR #6).

Commit de configuración: `0c8a531` - "Integración de SonarCloud con GitHub Actions".

## 3. Análisis inicial (línea base)

Primer análisis por GitHub Actions el 25/11/2026 a las 19:29 (commit `0c8a531`), marcado como evento **`baseline`** en Activity. Antes de cambiar nada de código.

| Métrica (Overall Code) | Valor inicial |
|---|---|
| Security | 12 issues · **E** |
| Reliability | 63 issues · **E** |
| Maintainability | 19 issues · **A** |
| Coverage | 0,0 % (no se genera informe de cobertura) |
| Duplications | 0,3 % |
| Líneas de código | 25k |

![Overall Code inicial (línea base, commit 0c8a531)](images/03_overall-inicial.png)

## 4. Incidencias resueltas

Proceso seguido para cada incidencia (guía, paso 9): incidencia de SonarCloud como origen - rama `fix/sonar-...` desde `main` - corrección mínima - tests/build en local - commit descriptivo - Pull Request contra `main` **del fork** con regla, fichero/línea y enlace a la incidencia → análisis de SonarCloud en la PR con Quality Gate en verde - merge.

| # | Incidencia SonarCloud | Tipo · Severidad | Fichero:línea | Rama | PR | Estado |
|---|---|---|---|---|---|---|
| 1 | 'd' is not modified in this loop (regla `javascript:S2189` – Loops should not be infinite) | Bug · Blocker | `frontend-ui/src/paginas/admin/AdminMetricasPage.jsx:42` | `fix/sonar-bucle-metricas` | [#1](https://github.com/Sofia-PL/GB05-cinASEE-Sofia/pull/1) | passed |
| 2 | API Traversal via unsanitized user input | Vulnerability · Medium | `frontend-ui/src/api/http.js:69` | `fix/sonar-api-traversal-http` | [#2](https://github.com/Sofia-PL/GB05-cinASEE-Sofia/pull/2) | passed |
| 3 | Avoid non-native interactive elements | Code smell · Medium | `frontend-ui/src/paginas/admin/AdminSalasPage.jsx:370` | `fix/sonar-interactivo-salas` | [#3](https://github.com/Sofia-PL/GB05-cinASEE-Sofia/pull/3) | passed |
| 4 | A form label must be associated with a control | Code smell · Medium | `frontend-ui/src/paginas/admin/AdminSalasPage.jsx:381` | `fix/sonar-label-salas-381` | [#4](https://github.com/Sofia-PL/GB05-cinASEE-Sofia/pull/4) | passed |
| 5 | A form label must be associated with a control | Code smell · Medium | `frontend-ui/src/paginas/admin/AdminSalasPage.jsx:408` | `fix/sonar-label-salas-408` | [#5](https://github.com/Sofia-PL/GB05-cinASEE-Sofia/pull/5) | passed |
| 6 (extra) | Use full commit SHA hash for this dependency (`githubactions:S7637`) | Vulnerability · High | `.github/workflows/sonar.yml:51` | `ci/analisis-condiciones-baseline` | [#6](https://github.com/Sofia-PL/GB05-cinASEE-Sofia/pull/6) | passed |

![Pull requests fusionadas en el fork](images/05_prs-github.png)

![Análisis de SonarCloud de cada PR: Quality Gate passed](images/06_sonar-prs.png)

![Ejecuciones del workflow en GitHub Actions, todas en verde](images/04_actions.png)

### Incidencia 1 — Bucle sin actualizar `d` (Bug · Blocker)

![Incidencia 1 en SonarCloud](images/09_inc1-sonar.png)

- **Regla:** `javascript:S2189` – *Loops should not be infinite* ("'d' is not modified in this loop")
- **Fichero:** `frontend-ui/src/paginas/admin/AdminMetricasPage.jsx:42` (función `diasEntre()`)
- **Enlace:** https://sonarcloud.io/project/issues?id=Sofia-PL_GB05-cinASEE-Sofia&open=AaIT44u9P1pFIjiJ0uiK
- **Rama:** `fix/sonar-bucle-metricas` · **Commit:** `107c214` · **PR:** [#1](https://github.com/Sofia-PL/GB05-cinASEE-Sofia/pull/1) · **Merge:** `2e10b5b`
- **Análisis de la PR:** check de GitHub Actions en verde y Quality Gate de SonarCloud *passed*.
- **Verificación en `main`:** tras el merge, el análisis de `main` marca la incidencia como **CLOSED · FIXED**. La corrección cierra además la incidencia gemela de la misma línea, *'ultimo' is not modified in this loop* (misma regla), que no era una de las elegidas.
- **Causa:** la variable del bucle `d` estaba declarada como `const` y solo se mutaba internamente con `d.setDate(...)`. Ninguna variable de la condición (`d`, `ultimo`) se reasignaba dentro del `while`, así que SonarCloud no puede garantizar que el bucle termine.
- **Corrección:** se sustituye el `while` por un `for` con `let d`, que en cada iteración se reasigna explícitamente al día siguiente (`new Date(año, mes, día + 1, 12)`). El resultado es idéntico (misma lista de fechas, ambos extremos incluidos y mismo límite `MAX_DIAS`), comprobado con cambios de horario, cambios de mes/año, años bisiestos, rango de un día y rango vacío. `npm run lint` y `npm run build` pasan.


### Incidencia 2 — API Traversal en `http.js` (Vulnerability · Medium)

- **Regla:** `jssecurity:S7044` – *API Traversal via unsanitized user input* (análisis de flujo de datos de seguridad)
- **Fichero señalado:** `frontend-ui/src/api/http.js:69` (punto donde se hace la petición)
- **Enlace:** https://sonarcloud.io/project/issues?id=Sofia-PL_GB05-cinASEE-Sofia&open=AaIT44vaP1pFIjiJ0uia
- **Rama:** `fix/sonar-api-traversal-http` · **PR:** [#2](https://github.com/Sofia-PL/GB05-cinASEE-Sofia/pull/2) · **Merge:** `be94655`
- **Causa:** las funciones de `frontend-ui/src/api/` (`analitica.js`, `cartelera.js`, `reservas.js`, `usuarios.js`) construían las rutas concatenando ids sin sanear. Un id con `../` (p. ej. `../../admin`) podía hacer que la petición llegara a otro endpoint de la API (`/api/v1/rooms/../../iam/users/1/role`).
- **Corrección (commit `41594c8`):** se aplica `encodeURIComponent` a cada id que entra en una ruta (22 llamadas). Con ids normales la URL no cambia; con `../` queda escapado (`..%2F..%2F...`) y no sale de su recurso. No se modifica `http.js`: el dato sin sanear venía de quienes construyen la ruta.
- **Iteraciones por el Quality Gate de la PR** (proceso de la guía: no hacer merge hasta que el análisis de la PR esté en verde):
  1. Falló *0 % Coverage on New Code* (la PR cambia más de 20 líneas, así que se aplica la condición de cobertura ≥ 80 %). Se añaden **45 tests con Vitest** (`frontend-ui/tests/api.test.js`) que comprueban, para cada una de las 22 funciones, que un id normal genera la misma ruta y que `../../admin` queda codificado; y el workflow ejecuta los tests y envía el informe `lcov` a SonarCloud (`sonar.tests`, `sonar.javascript.lcov.reportPaths`). Commits `6651ce1` y `05650c7`.
  2. Falló *Security Rating C on New Code* por la regla `githubactions:S6505` (el nuevo `npm ci` del workflow sin `--ignore-scripts` permite ejecutar scripts de instalación de dependencias). Se añade `--ignore-scripts`. Commit `ff4f745`.
- **Resultado del análisis de la PR:** Quality Gate **passed** · 0 New issues · 0 Security Hotspots · **100 % Coverage on New Code** · 0 % Duplication.

- **Verificación en `main`:** tras el merge, el análisis de `main` marca la incidencia como **CLOSED · FIXED** y el Quality Gate de `main` pasa a **OK**.


### Incidencia 3 — Elemento interactivo no nativo (Code smell · Medium)

- **Regla:** *Avoid non-native interactive elements* (accesibilidad)
- **Fichero:** `frontend-ui/src/paginas/admin/AdminSalasPage.jsx:370` (fondo del modal, `.admin-modal-backdrop`)
- **Enlace:** https://sonarcloud.io/project/issues?id=Sofia-PL_GB05-cinASEE-Sofia&open=AaIT44u4P1pFIjiJ0uh0
- **Rama:** `fix/sonar-interactivo-salas` · **Commit:** `81e7f5e` · **PR:** [#3](https://github.com/Sofia-PL/GB05-cinASEE-Sofia/pull/3)
- **Causa:** un `<div>` con `onClick` no se puede usar con teclado ni lo anuncian los lectores de pantalla como interactivo.
- **Corrección:** se añaden `role="button"`, `tabIndex={0}` y `onKeyDown` (Enter y Espacio) para que se comporte igual con teclado que con ratón. No cambia el aspecto (esos atributos no aplican estilos). `lint`, `build` y los 45 tests pasan.
- **Análisis de la PR:** Quality Gate **passed** · 0 New issues (la condición de cobertura no se aplica a cambios de menos de 20 líneas).


### Incidencia 4 — Label sin asociar (Code smell · Medium)

- **Regla:** *A form label must be associated with a control* (accesibilidad)
- **Fichero:** `frontend-ui/src/paginas/admin/AdminSalasPage.jsx:381` (label "Nombre de la Sala"; tras el merge de la PR #3 la misma línea pasó a ser la 393)
- **Enlace:** https://sonarcloud.io/project/issues?id=Sofia-PL_GB05-cinASEE-Sofia&open=AaIT44u4P1pFIjiJ0uh2
- **Rama:** `fix/sonar-label-salas-381` · **Commit:** `d480c8e` · **PR:** [#4](https://github.com/Sofia-PL/GB05-cinASEE-Sofia/pull/4)  · **Merge:** `9291131`
- **Causa:** el `<label>` no estaba enlazado con su `<input>`: al hacer clic en el texto no se activaba el campo y los lectores de pantalla no anunciaban el nombre del campo.
- **Corrección:** `htmlFor="sala-nombre"` en el label e `id="sala-nombre"` en el input (id único en la aplicación). `lint`, `build` y los 45 tests pasan.
- **Análisis de la PR:** Quality Gate **passed** · 0 New issues.


### Incidencia 5 — Label sin asociar (Code smell · Medium)

- **Regla:** *A form label must be associated with a control* (accesibilidad)
- **Fichero:** `frontend-ui/src/paginas/admin/AdminSalasPage.jsx:408` (label "Precio Mínimo por Entrada (€)"; tras los merges de las PRs #3 y #4 la misma línea pasó a ser la 421)
- **Enlace:** https://sonarcloud.io/project/issues?id=Sofia-PL_GB05-cinASEE-Sofia&open=AaIT44u4P1pFIjiJ0uh4
- **Rama:** `fix/sonar-label-salas-408` · **Commit:** `e38256e` · **PR:** [#5](https://github.com/Sofia-PL/GB05-cinASEE-Sofia/pull/5) · **Merge:** `d30bee4`
- **Causa:** el `<label>` no estaba enlazado con su `<input>`.
- **Corrección:** `htmlFor="sala-precio-minimo"` en el label e `id="sala-precio-minimo"` en el input (id único, comprobado con `grep`). `lint`, `build` y los 45 tests pasan.


### Incidencia 6 (extra) — Acciones de GitHub sin fijar a SHA (Vulnerability · High)

- **Regla:** `githubactions:S7637` – *Use full commit SHA hash for this dependency*
- **Fichero:** `.github/workflows/sonar.yml:51` (`SonarSource/sonarqube-scan-action@v8.5.1`; la línea pasó a la 55 al añadir el paso de configuración de la misma PR)
- **Enlace:** https://sonarcloud.io/project/issues?id=Sofia-PL_GB05-cinASEE-Sofia&open=AaIT-i4gP79kC-YzmYuQ
- **Rama:** `ci/analisis-condiciones-baseline` · **Commit:** `278e4e9` · **PR:** [#6](https://github.com/Sofia-PL/GB05-cinASEE-Sofia/pull/6) · **Merge:** `b42cba2`
- **Análisis de la PR:** Quality Gate **passed** · 0 New issues · 0 Security Hotspots.
- **Causa:** las acciones se referenciaban por etiqueta (`@v4`, `@v8.5.1`). Una etiqueta se puede mover a otro commit, así que alguien con control del repositorio de la acción podría cambiar el código que se ejecuta en nuestro CI (con acceso a `SONAR_TOKEN`).
- **Corrección:** las cuatro acciones se fijan al SHA completo del commit, con la versión exacta como comentario. El workflow ejecuta exactamente el mismo código que antes.

| Acción | Antes | Después |
|---|---|---|
| actions/checkout | `@v4` | `@11d5960a326750d5838078e36cf38b85af677262 # v4.4.0` |
| actions/setup-java | `@v4` | `@cf277c60eb25467037889841efdb72551f06f6c3 # v4.9.1` |
| actions/setup-node | `@v4` | `@49933ea5288caeca8642d1e84afbd3f7d6820020 # v4.4.0` |
| SonarSource/sonarqube-scan-action | `@v8.5.1` | `@70bad232163b09d998ea0707ee80c0ec80798c16 # v8.5.1` |

### Cambio de configuración — Análisis en las mismas condiciones que la línea base (misma PR #6)

- **Commit:** `46e498f`
- **Motivo:** desde la PR #2 el workflow instala las dependencias del frontend (`npm ci`) para ejecutar los tests. Con `node_modules` presente, el analizador de JavaScript ejecuta reglas basadas en tipos que no se ejecutaban en la línea base, y aparecen 20 bugs de código antiguo (ver sección 5). Para que la comparación con la línea base mida los cambios del código y no un cambio del analizador, el análisis debe hacerse en las mismas condiciones.
- **Cambio:** nuevo paso en `sonar.yml`, después de los tests y antes del análisis, que borra `frontend-ui/node_modules` (el informe `coverage/lcov.info` se conserva).
- **Efecto:** esas 20 incidencias dejan de detectarse. **No se cuentan como corregidas**: desaparecen por el cambio de condiciones del análisis, no por cambios en el código. Quedan documentadas como trabajo futuro (sección 6).


### Notas del proceso

- En la página del fork aparece "97 commits ahead / 96 behind Gwen-p/CinAsee:main". Es esperado: antes del primer análisis se reescribieron los mensajes de commit del fork (sin cambiar código ni autores), así que los hashes ya no coinciden con los del repositorio del grupo. Nunca se usa "Sync fork": el fork es independiente.
- Los merges se hacen desde la web de GitHub con el correo de educación.
- Las ramas `fix/sonar-*` no se borran tras el merge para mantener la trazabilidad.
- Todos los commits desde la integración de SonarCloud tienen como autora a Sofia-PL (correo de la universidad). En los commits *Merge pull request #N* el *committer* que registra Git es `GitHub <noreply@github.com>`, porque los merges se hicieron desde la web de GitHub.
- Durante el proceso, el Quality Gate de `main` (*Sonar way*) estuvo en rojo por dos condiciones del código nuevo ajenas a las incidencias elegidas: **Security Rating C** (regla `githubactions:S7637` en `sonar.yml`) y **Coverage 0 %** (el frontend no tenía tests). Pasó a **Passed** con la PR #2 (tests con Vitest y envío de la cobertura) y la incidencia de `sonar.yml` se corrigió en la PR #6. El Quality Gate final de `main` es **Passed**.

## 5. Análisis final y evolución

**Estado intermedio tras las PR #1 y #2** (análisis de `main`, commit `be94655`): Quality Gate **Passed** (antes *Failed*) · 0 New Issues · **Coverage on New Code 95,65 %** (23 líneas nuevas a cubrir) · 0 % Duplications · 0 Security Hotspots.



### Evolución por análisis (rama `main`, datos de la API pública de SonarCloud)

| Análisis | Commit | Total | Security | Reliability | Maintainability | Bugs / Vuln. / Smells |
|---|---|---|---|---|---|---|
| 25/11 18:29 (**baseline**) | `0c8a531` | 75 | 12 | 63 | 19 | 5 / 12 / 58 |
| 29/11 (merge PR #1) | `2e10b5b` | 73 | 12 | 61 | 19 | 3 / 12 / 58 |
| 29/11 (merge PR #2) | `be94655` | 92 | 11 | 81 | 19 | 23 / 11 / 58 |
| 29/11 (merge PR #3) | `c56adab` | 91 | 11 | 80 | 18 | 23 / 11 / 57 |
| 29/11 (merge PR #4) | `9291131` | 90 | 11 | 79 | 18 | 23 / 11 / 56 |
| 29/11 (merge PR #5) | `d30bee4` | 89 | 11 | 78 | 18 | 23 / 11 / 55 |
| 29/11 (merge PR #6, **final**) | `b42cba2` | **68** | **10** | **58** | **18** | **3 / 10 / 55** |

Una misma incidencia puede afectar a varias calidades, por eso las columnas suman más que el total.

**Por qué sube el total en el análisis de `be94655`.** En la PR #2 se añadió `npm ci` en `frontend-ui` al workflow (necesario para ejecutar los tests y enviar la cobertura). Con las dependencias instaladas, el analizador de JavaScript puede resolver los tipos y ejecutar reglas que antes no podía: `javascript:S9383` (promesas sin `await`/`.catch`, 18), `javascript:S3403` (comparación `===` que siempre es falsa, 1) y `javascript:S2871` (`sort()` sin comparador, 1). Son **20 bugs que ya existían en código antiguo** (líneas de commits anteriores al baseline): no los introduce ningún cambio de esta práctica, y por eso todas las PRs dieron "0 New issues". En la PR #6 el análisis vuelve a hacerse **en las mismas condiciones que la línea base** (sin `node_modules`), así que esas 20 dejan de detectarse. SonarCloud las marca como *FIXED*, pero **no son correcciones**: siguen en el código y quedan como trabajo futuro (sección 6).

### Resultado final frente a la línea base

| Métrica | Línea base (`0c8a531`) | Final (`b42cba2`) | Cambio |
|---|---|---|---|
| Incidencias totales | 75 | **68** | −7 |
| Security | 12 (nota E) | **10** (nota E) | −2 |
| Reliability | 63 (nota E) | **58** (nota **D**) | −5 · sube de nota |
| Maintainability | 19 (nota A) | **18** (nota A) | −1 |
| Bugs / Vulnerabilities / Code smells | 5 / 12 / 58 | **3 / 10 / 55** | −2 / −2 / −3 |
| Quality Gate de `main` | Failed | **Passed** | ✅ |

**Cuadre:** 75 − 7 corregidas en las PRs #1–#6 + 20 aparecidas al instalar dependencias − 20 que dejan de detectarse al volver a las condiciones de la línea base = **68**.

**Incidencias corregidas (7):**

| PR | Regla | Fichero |
|---|---|---|
| #1 | `javascript:S2189` ×2 (bucle `'d'` y gemela `'ultimo'`) | `AdminMetricasPage.jsx` |
| #2 | `jssecurity:S7044` (API Traversal) | `frontend-ui/src/api/http.js` |
| #3 | `javascript:S6848` (elemento interactivo no nativo) | `AdminSalasPage.jsx` |
| #4 | `javascript:S6853` (label L381) | `AdminSalasPage.jsx` |
| #5 | `javascript:S6853` (label L408) | `AdminSalasPage.jsx` |
| #6 | `githubactions:S7637` (acciones fijadas a SHA) | `.github/workflows/sonar.yml` |

Además, la cobertura del frontend se sigue enviando a SonarCloud (el informe `lcov.info` se conserva tras borrar `node_modules`).

![Overall Code final (commit b42cba2)](images/07_overall-final.png)

![Activity: evolución de las incidencias desde el evento baseline hasta el análisis final (68)](images/08_activity-final.png)

## 6. Conclusiones y trabajo futuro

- SonarCloud integrado en el ciclo de desarrollo: cada PR se analiza automáticamente y no se fusiona hasta que su Quality Gate está en verde. En la PR #2 esto obligó a añadir tests (cobertura del código nuevo) y a corregir un problema de seguridad del propio workflow antes del merge.
- 7 incidencias corregidas (1 bug Blocker + su gemela, 2 vulnerabilidades, 3 code smells de accesibilidad), con una rama y una PR por incidencia.
- Se añadieron 45 tests de frontend (Vitest) y la publicación de cobertura en SonarCloud.
- **Trabajo futuro:**
  - Corregir los 20 bugs latentes detectados con análisis basado en tipos (18 × `javascript:S9383` promesas sin gestionar, en `CompraPage.jsx`, `LogInPage.jsx` y otras páginas; `javascript:S3403` en `AdminSalasPage.jsx:187`; `javascript:S2871` en `TaquillaVentaPage.jsx:264`) y, después, volver a analizar con las dependencias instaladas para aprovechar todas las reglas.
  - Sacar del repositorio las credenciales de desarrollo heredadas del proyecto del grupo (`docker-compose.yml`, regla `secrets:S6697`; script `generate-dev-token.ps1`) y pasarlas a variables de entorno / fichero `.env` no versionado.

## 7. Comprobaciones finales (sección 11 de la guía)

| Comprobación | Estado |
|---|---|
| Repositorio de GitHub público (fork de Gwen-p/CinAsee) y con el workflow y las PRs visibles | ✅ |
| Proyecto de SonarCloud público y visible sin iniciar sesión | ✅ |
| Actions: análisis inicial (`0c8a531`) y final (`b42cba2`) en verde (7 ejecuciones en `main`, todas *success*) | ✅ |
| Al menos 5 PRs fusionadas, cada una enlazada a su incidencia de SonarCloud (PRs #1–#6, todas contra `main` del fork) | ✅ |
| Las 6 incidencias elegidas aparecen como CLOSED · FIXED en SonarCloud | ✅ |
| Activity refleja la mejora entre el primer y el último análisis (75 → 68) | ✅ |
| Quality Gate de `main`: Passed (cobertura del código nuevo 84,6 %, duplicados 0 %, notas A) | ✅ |
| Ningún token ni secreto propio en el repositorio (`SONAR_TOKEN` solo como `${{ secrets.SONAR_TOKEN }}`) | ✅ |

## 8. Entrega

```
Repositorio GitHub: https://github.com/Sofia-PL/GB05-cinASEE-Sofia
Proyecto SonarCloud: https://sonarcloud.io/project/overview?id=Sofia-PL_GB05-cinASEE-Sofia
Componente(s) analizado(s): proyecto completo (5 microservicios Spring Boot + frontend-ui). Incidencias corregidas en frontend-ui y en el workflow de CI.
```
