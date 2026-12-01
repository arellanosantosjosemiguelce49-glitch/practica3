# Práctica 3: Conflictos de fusión, stash y colaboración

**Materia:** Fundamentos de Ingeniería de Software
**Unidad:** 4 - Git y GitHub
**Profesor:** Diego Alberto Bollas Paredes
**Alumno:** José Miguel Arellano Santos
**Fecha:** 1 de diciembre de 2026
**Repositorio:** https://github.com/arellanosantosjosemiguelce49-glitch/practica3

---

## Introducción

En las prácticas anteriores trabajé yo solo y todo salía en línea recta: hacía un cambio, lo guardaba y lo subía. Pero en un proyecto real pasan otras cosas: te interrumpen cuando estás a la mitad de una tarea, dos personas cambian la misma línea de un archivo, alguien sube cambios antes que tú o quieres proponer una mejora en un proyecto que no es tuyo.

En esta práctica probé todas esas situaciones en mi servidor con Ubuntu (una máquina virtual), usando el repositorio `practica-git` de las prácticas anteriores. Practiqué cómo guardar trabajo a medias con `stash`, cómo provocar y resolver un conflicto de fusión, cómo simular que trabajo con una compañera usando dos copias del repositorio, cómo hacer un fork con Pull Request y cómo marcar una versión con una etiqueta (`tag`).

Igual que en la práctica 1, mi rama principal se llama `main` y no `master` como dice la guía, así que en todos los comandos usé `main`. La conexión con GitHub sigue siendo por SSH.

---

## Desarrollo

### Parte A. Guardar cambios a medias con `stash`

La idea de esta parte es que estoy editando algo, me piden arreglar otra cosa urgente y no quiero hacer commit de algo que todavía no termino.

#### Paso 1. Partir de un estado limpio

Entré a mi repositorio, me aseguré de estar en `main`, lo actualicé y revisé el estado.

```bash
cd practica-git
git switch main
git pull
git status
```

**Resultado:** Git respondió `Already up to date` y `nothing to commit, working tree clean`, o sea que no tenía cambios pendientes y podía empezar.

![Paso 1: estado limpio](imagenes/A01_estado_limpio.png)

#### Paso 2. Empezar un cambio sin terminarlo

Agregué una tarea a medias al archivo `pendientes.md` y revisé el estado.

```bash
echo "- tarea a medias (borrador)" >> pendientes.md
git status
```

**Resultado:** `pendientes.md` apareció en rojo como *modified*, es decir, con cambios que todavía no están preparados.

![Paso 2: archivo modificado](imagenes/A02_cambio_borrador.png)

#### Paso 3. Guardar el trabajo en el stash

Con `git stash` guardé ese cambio en un "cajón temporal" para poder dejar el árbol limpio sin hacer commit.

```bash
git stash push -m "borrador de tareas"
git status
git stash list
```

**Resultado:** Git avisó `Saved working directory and index state On main: borrador de tareas`. Después `git status` volvió a decir que todo estaba limpio y `git stash list` mostró `stash@{0}: On main: borrador de tareas`, que es mi cambio guardado.

![Paso 3: stash creado](imagenes/A03_stash.png)

#### Paso 4. Atender la urgencia

Con el árbol limpio, creé una rama para la corrección, agregué mi nombre al `README.md`, hice el commit y lo fusioné en `main`.

```bash
git switch -c corrige-readme
echo "Autor: Arellano Santos Jose Miguel" >> README.md
git add README.md
git commit -m "agrega autor al README"
git switch main
git merge corrige-readme
```

**Resultado:** se creó el commit `ce01c1c` y la fusión fue *Fast-forward* (`fecc303..ce01c1c`), con 1 archivo cambiado.

**Un problema que tuve:** la primera vez escribí `git marge` en lugar de `git merge` y Git respondió `'marge' is not a git command`, sugiriendo el comando correcto. Lo escribí bien y ya funcionó.

![Paso 4: rama corrige-readme y merge](imagenes/A04_rama_corrige_readme.png)

#### Paso 5. Recuperar mi borrador

Ya resuelta la urgencia, saqué mi borrador del stash.

```bash
git stash pop
git status
cat pendientes.md
```

**Resultado:** el cambio regresó a `pendientes.md` y Git eliminó el stash (`Dropped refs/stash@{0}`). Con `cat` comprobé que la línea `- tarea a medias (borrador)` volvió a estar en el archivo. Además, `git status` indicó que `main` iba 1 commit adelante de `origin/main`, por el commit del README.

![Paso 5: stash pop](imagenes/A05_stash_pop.png)

Después "terminé" la tarea, la guardé con un commit y la subí a GitHub.

```bash
git add .
git commit -m "agrega tarea pendiente"
git push
```

**Resultado:** se creó el commit `234f20d` y el `push` subió `fecc303..234f20d`. Al hacer el push apareció un aviso de `Permanently added the ECDSA host key ... to the list of known hosts`; es normal, SSH solo guardó la huella del servidor de GitHub.

![Paso 5: commit y push](imagenes/A06_commit_push.png)

#### Punto de control A

Revisé que el stash estuviera vacío y que el historial tuviera mis dos commits.

```bash
git stash list
git log --oneline
```

**Resultado:** `git stash list` no mostró nada y en `git log --oneline` aparecen `agrega tarea pendiente` y `agrega autor al README`, junto con los commits de las prácticas anteriores.

![Punto de control A](imagenes/A07_punto_control.png)

---

### Parte B. Provocar y resolver un conflicto de fusión

Aquí creé a propósito dos ramas que cambian **la misma línea** del mismo archivo. Git no sabe cuál conservar y me pide que yo decida.

#### Paso 1. Crear dos ramas que parten del mismo punto

Primero creé la rama `version-a` desde `main`.

```bash
git switch main
git switch -c version-a
```

![Paso 1: rama version-a](imagenes/B01_rama_version_a.png)

En esa rama cambié la primera línea de `pendientes.md` con el comando `sed` (que reemplaza una línea del archivo por otro texto) y guardé el cambio.

```bash
sed -i.bak '1s/.*/# lista de pendientes (version A)/' pendientes.md && rm pendientes.md.bak
git add pendientes
git add pendientes.md
git commit -m "cambia titulo version A"
```

**Resultado:** se creó el commit `fb8a54a` con 1 inserción y 1 eliminación.

**Un problema que tuve:** en el primer `git add` escribí `pendientes` sin la extensión y Git respondió `fatal: pathspec 'pendientes' did not match any files`. Lo repetí con el nombre completo, `pendientes.md`, y ya se pudo.

![Paso 1: commit en version-a](imagenes/B02_commit_version_a.png)

Luego regresé a `main` y creé la rama `version-b`, que parte del mismo punto, pero con un título distinto en la misma línea.

```bash
git switch main
git switch -c version-b
sed -i.bak '1s/.*/# pendientes del proyecto(version B)/' pendientes.md && rm pendientes.md.bak
git add pendientes.md
git commit -m "cambia titulo version B"
```

**Resultado:** se creó el commit `686543a`. Ahora tengo dos ramas que cambiaron la línea 1 de `pendientes.md` de forma diferente.

![Paso 1: rama version-b](imagenes/B03_rama_version_b.png)

#### Paso 2. Fusionar la primera rama

```bash
git switch main
git merge version-a
```

**Resultado:** la fusión salió sin problema, de tipo *Fast-forward* (`234f20d..fb8a54a`), con `pendientes.md | 2 +-`. Aquí también escribí `marge` la primera vez y lo corregí.

![Paso 2: merge de version-a](imagenes/B04_merge_version_a.png)

#### Paso 3. Fusionar la segunda rama (aparece el conflicto)

```bash
git merge version-b
```

**Resultado:** Git mostró:

```
Auto-merging pendientes.md
CONFLICT (content): Merge conflict in pendientes.md
Automatic merge failed; fix conflicts and then commit the result.
```

Esto pasó porque `main` ya tenía la versión A y `version-b` cambió esa misma línea desde el mismo punto de partida, entonces Git no pudo decidir cuál dejar.

![Paso 3: conflicto](imagenes/B05_conflicto.png)

#### Paso 4. Entender las marcas del conflicto

```bash
git status
cat pendientes.md
```

**Resultado:** `git status` dijo `You have unmerged paths` y mostró `both modified: pendientes.md`. También me recordó que puedo cancelar todo con `git merge --abort`. Al abrir el archivo con `cat`, Git había metido unas marcas:

```
<<<<<<< HEAD
# lista de pendientes (version A)
=======
# pendientes del proyecto(version B)
>>>>>>> version-b
```

Lo que está entre `<<<<<<< HEAD` y `=======` es mi versión actual (la de `main`, con la versión A). Lo que está entre `=======` y `>>>>>>> version-b` es la versión de la rama que quiero fusionar.

![Paso 4: marcas del conflicto](imagenes/B06_marcas_conflicto.png)

#### Paso 5. Resolver el conflicto

Abrí el archivo con el editor `nano`, borré las tres marcas y dejé un solo título: `#lista de pendientes del proyecto`.

```bash
nano pendientes.md
```

![Paso 5: edición con nano](imagenes/B07_edicion_nano.png)

#### Paso 6. Terminar la fusión

Con el archivo arreglado, lo preparé y guardé la fusión como un commit.

```bash
git add pendientes.md
git commit -m "resuelve conflicto del titulo pendientes"
git log --oneline --graph
```

**Resultado:** se creó el commit `778b64c`. En el gráfico se ve cómo `version-a` y `version-b` salen del mismo commit y se vuelven a unir en el commit de fusión sobre `main`.

![Paso 6: commit y gráfico](imagenes/B08_commit_resolucion_graph.png)

Después borré las dos ramas, que ya no necesitaba, y subí el resultado.

```bash
git branch -d version-a version-b
git push
```

**Un problema que tuve:** el primer `git push` falló con `Could not resolve hostname github.com: Temporary failure in name resolution`, porque la máquina virtual perdió la conexión a internet un momento (también salió un aviso de `Reset adapter` de la red). Cuando volvió la conexión repetí `git push` y ya subió (`234f20d..778b64c`).

![Paso 6: borrar ramas y push](imagenes/B09_push_ramas.png)

#### Punto de control B

```bash
git status
grep -r "<<<<<<<" .
```

**Resultado:** `git status` dijo `nothing to commit, working tree clean` y `grep` no encontró ninguna marca de conflicto en los archivos. El commit "resuelve conflicto del titulo pendientes" ya aparece en el historial (se ve en la captura del paso 6).

![Punto de control B](imagenes/B10_punto_control.png)

---

### Parte C. Simular colaboración con dos copias del repositorio

Aquí simulé que trabajo con una compañera. Como no tengo una compañera real, la "compañera" es una segunda copia del mismo repositorio en otra carpeta.

#### Paso 1. Clonar una segunda copia

```bash
cd ..
git clone git@github.com:arellanosantosjosemiguelce49-glitch/practica-git.git
git clone git@github.com:arellanosantosjosemiguelce49-glitch/practica-git.git practica-git-companera
cd practica-git-companera
```

**Un problema que tuve:** en el primer intento Git respondió `destination path 'practica-git' already exists and is not an empty directory`, porque esa carpeta ya existía. Lo solucioné poniendo un nombre distinto al final del comando, `practica-git-companera`, y ahí sí se descargó todo.

![Paso 1: clonar la copia de la compañera](imagenes/C01_clone_companera.png)

#### Paso 2. La "compañera" hace un cambio y lo sube

Dentro de la carpeta de la compañera agregué una tarea y la subí.

```bash
echo "- revisar documentacion de github" >> pendientes.md
git add .
git commit -m "companera:agrega tarea de documentacion"
git push
```

**Resultado:** se creó el commit `0dd79d8` y se subió a GitHub (`778b64c..0dd79d8`).

![Paso 2: commit de la compañera](imagenes/C02_commit_companera.png)

#### Paso 3. Mi copia todavía no tiene ese cambio

Regresé a mi carpeta original y revisé mi historial.

```bash
cd ../practica-git
git log --oneline -3
```

**Resultado:** el commit de la compañera no aparece. Lo último que veo es `778b64c resuelve conflicto del titulo pendientes`, porque mi copia no se ha actualizado.

![Paso 3: mi copia sin el cambio](imagenes/C03_log_sin_cambio.png)

#### Paso 4. Ver qué hay en el remoto antes de traerlo

```bash
git fetch
git log --oneline main..origin/main
```

**Resultado:** apareció el commit `0dd79d8 companera:agrega tarea de documentacion`. `git fetch` solo descarga la información de lo que hay en GitHub, pero no cambia mis archivos.

![Paso 4: git fetch](imagenes/C04_fetch.png)

#### Paso 5. Traer los cambios

```bash
git pull
cat pendientes.md
git log --oneline -4
```

**Resultado:** la fusión fue *Fast-forward* (`778b64c..0dd79d8`). Con `cat` vi la tarea `- revisar documentacion de github` dentro de mi archivo y en el historial ya aparece el commit de la compañera.

![Paso 5: git pull](imagenes/C05_pull.png)

#### Paso 6. Un `push` rechazado

Primero la compañera subió otra tarea:

```bash
cd ../practica-git-companera
echo "- tarea de la companera2" >> pendientes.md
git add . && git commit -m "companera: tarea 2" && git push
```

**Resultado:** commit `de89915`, subido a GitHub (`0dd79d8..de89915`).

![Paso 6: segunda tarea de la compañera](imagenes/C06_companera_tarea2.png)

Después, en mi copia, agregué mi propia tarea **sin hacer `git pull` antes** e intenté subirla.

```bash
cd ../practica-git
echo "- tarea mia 2" >> pendientes.md
git add . && git commit -m "agrega mi tarea 2"
git push
```

**Resultado:** mi commit local se creó (`b640c80`), pero el `push` fue rechazado con este error:

```
! [rejected]        main -> main (fetch first)
```

Git me avisó que en GitHub hay trabajo que yo no tengo en mi copia, y no me deja subir para no borrar lo de la compañera. La solución es traer primero lo que hay en GitHub:

```bash
git pull --no-rebase
```

**Resultado:** como los dos agregamos líneas al final del mismo archivo, apareció otro conflicto: `CONFLICT (content): Merge conflict in pendientes.md`.

![Paso 6: push rechazado y conflicto](imagenes/C07_push_rechazado_conflicto.png)

Resolví el conflicto dejando las dos tareas y subí la fusión (quedó como el commit `aa64076`).

```bash
git add pendientes.md
git commit -m "fusion tarea ambos"
git push
```

**Un problema que tuve:** cuando revisé `pendientes.md` en GitHub me di cuenta de que el archivo **todavía tenía las marcas del conflicto** (`<<<<<<< HEAD`, `=======` y `>>>>>>> de89915...`). Es decir, no las borré completas y las subí así.

![Marcas del conflicto en GitHub](imagenes/C08_github_marcas.png)

Lo corregí más tarde. Busqué las marcas con `grep` (la primera vez lo escribí sin espacio, `grep -r"<<<<<<<" .`, y salió `invalid option`), edité `pendientes.md` para quitarlas y subí el arreglo.

```bash
git add pendientes.md
git commit -m "funsiona tareas ambos"
git push
```

**Resultado:** commit `b9920c0` (3 inserciones y 3 eliminaciones) y push `aa64076..b9920c0`. Con eso el archivo quedó limpio y con las tareas de las dos copias.

![Corrección de las marcas](imagenes/C09_correccion_marcas.png)

#### Punto de control C

En GitHub el historial muestra los commits de las dos copias (el mío y los de la "compañera"), y `pendientes.md` ya tiene la tarea de la compañera y la mía, sin marcas de conflicto después de la corrección `b9920c0`.

---

### Parte D. Fork y Pull Request

Aquí quise proponer un cambio a un proyecto que no es mío. Como no tengo permiso para escribir en él, primero hice un **fork**, que es una copia del proyecto en mi propia cuenta de GitHub. Usé el repositorio de práctica `octocat/Spoon-Knife`.

#### Paso 1. Hacer el fork

Abrí `https://github.com/octocat/Spoon-Knife` en GitHub y presioné **Fork → Create fork**. Se creó mi copia, `arellanosantosjosemiguelce49-glitch/Spoon-Knife`, que dice `forked from octocat/Spoon-Knife`.

![Paso 1: fork creado](imagenes/D01_fork.png)

#### Paso 2. Clonar mi fork

```bash
cd ..
git clone git@github.com:arellanosantosjosemiguelce49-glitch/Spoon-Knife.git
cd Spoon-Knife
```

**Resultado:** se descargó mi fork en la carpeta `Spoon-Knife`.

![Paso 2: clonar el fork](imagenes/D02_clone_fork.png)

#### Paso 3. Conectar el repositorio original como `upstream`

```bash
git remote add upstream https://github.com/octocat/Spoon-Knife.git
git remote -v
```

**Resultado:** ahora tengo dos remotos: `origin`, que es mi fork, y `upstream`, que es el repositorio original de octocat.

![Paso 3: remoto upstream](imagenes/D03_upstream.png)

#### Paso 4. Crear una rama y hacer mi aporte

```bash
git switch -c mi-primera-contribucion
echo "hola, soy jose miguel y estoy practicando git" > saludo.txt
git add saludo.txt
git commit -m "agrega saludo de practica"
git push -u origin mi-primera-contribucion
```

**Resultado:** se creó el commit `08ba040` con el archivo nuevo `saludo.txt` y la rama `mi-primera-contribucion` se subió a mi fork. GitHub incluso me dio el enlace para crear el Pull Request.

![Paso 4: rama, commit y push](imagenes/D04_rama_commit_push.png)

#### Paso 5. Abrir el Pull Request

Desde GitHub presioné **Compare & pull request**, revisé que el destino fuera `octocat:main` (el repositorio original) y que mi rama fuera `mi-primera-contribucion`, le puse el título **practicapull** y lo creé.

**Resultado:** se abrió el Pull Request **#42534** con estado *Open*, 1 commit y 1 archivo cambiado. GitHub muestra `Merge is blocked: User does not have push access to the repository`. Eso es normal, porque solo los dueños del proyecto original pueden aceptar el cambio. Lo importante es que el proceso es el mismo que en un proyecto real.

![Paso 5: Pull Request abierto](imagenes/D05_pull_request.png)

#### Paso 6. Mantener mi fork actualizado

```bash
git switch main
git fetch upstream
git merge upstream/main
git push
```

**Resultado del `fetch`:** descargó las ramas del proyecto original (`change-the-title`, `main` y `test-branch`).

![Paso 6: fetch upstream](imagenes/D06_fetch_upstream.png)

**Un problema que tuve:** otra vez escribí `marge` en vez de `merge` y salió el mismo error con la sugerencia.

![Paso 6: error al escribir marge](imagenes/D07_error_marge.png)

Al corregirlo, `git merge upstream/main` respondió `Already up to date.` y `git push` respondió `Everything up-to-date`, o sea que mi fork ya estaba al día con el original.

![Paso 6: merge y push](imagenes/D08_merge_push.png)

#### Punto de control D

`git remote -v` muestra `origin` (mi fork) y `upstream` (el original):

![Punto de control D: git remote -v](imagenes/D09_remote_control.png)

Mi fork aparece en mi perfil de GitHub y ahora tiene 2 ramas (`main` y `mi-primera-contribucion`):

![Punto de control D: mi fork en GitHub](imagenes/D10_fork_github.png)

Mi Pull Request aparece en el repositorio original `octocat/Spoon-Knife`, como se ve en la captura del Paso 5.

---

### Parte E. Etiquetas (tags)

Una etiqueta sirve para marcar un commit importante, por ejemplo una versión terminada. Creé la etiqueta `v1.0` en mi repositorio `practica-git`.

```bash
cd ../practica-git
git tag -a v1.0 -m "primera version estable"
git tag
git push origin v1.0
```

**Resultado:** `git tag` mostró `v1.0` y el `push` creó la etiqueta en GitHub (`* [new tag] v1.0 -> v1.0`).

![Parte E: crear la etiqueta](imagenes/E01_tag.png)

En GitHub, en la sección **Tags**, aparece `v1.0` asociada al commit `aa64076`, con enlaces para descargarla en `zip` y `tar.gz`.

![Parte E: etiqueta en GitHub](imagenes/E02_tags_github.png)

Me di cuenta de que `v1.0` quedó sobre el commit `aa64076`, que es el que todavía tenía las marcas del conflicto que corregí después con `b9920c0`.

---

### Final

#### Paso 1. Rama `final` con tres archivos y un commit por archivo

Me regresé a `main`, la actualicé y creé la rama `final`. En ella creé tres archivos y guardé cada uno con su propio commit.

```bash
cd ~/practica-git
git switch main
git pull
git switch -C final
echo "# archivo1" > archivo1.md
git add archivo1.md && git commit -m "agrega archivo1"
echo "# archivo2" > archivo2.md
git add archivo2.md && git commit -m "agrega archivo2"
echo "# archivo3" > archivo3.md
git add archivo3.md && git commit -m "agrega archivo3"
```

**Resultado:** se crearon tres commits, uno por archivo: `44c1dc3` (archivo1), `2f6e51a` (archivo2) y `e2cc9fb` (archivo3).

**Un problema que tuve:** con el archivo 2 hice `git add archivo2.md` antes de crearlo y Git respondió `fatal: pathspec 'archivo2.md' did not match any files`. Como los comandos estaban unidos con `&&`, el commit tampoco se hizo. Creé el archivo con `echo` y repetí el `add` y el `commit`, y ya funcionó.

![Final: rama final con tres commits](imagenes/F01_rama_final.png)

> **Pendiente:** pasos 2 al 5 del Final (conflicto con otra rama, uso de `stash`, Pull Request fusionado y etiqueta `v1.1`). Agregarlos aquí con sus capturas cuando estén hechos, o borrar esta sección si no se entrega.

---

## Conclusiones

Con esta práctica aprendí a manejar situaciones que pasan todo el tiempo cuando se trabaja en equipo. Con `git stash` pude guardar un cambio a medias, atender una urgencia en otra rama y luego recuperar mi borrador sin perder nada. También vi que un conflicto de fusión no es un error grave: es Git pidiéndome que yo decida qué versión dejar. Aprendí a leer las marcas `<<<<<<<`, `=======` y `>>>>>>>`, a borrarlas y a terminar la fusión con `add` y `commit`, y que si me asusto puedo cancelar con `git merge --abort`.

Lo que más me dejó aprendizaje fue lo que me pasó en la Parte C. El `push` rechazado me enseñó que Git no me deja subir cuando alguien más subió cambios antes, y que primero hay que traerlos con `fetch` o `pull`. Además, subí el archivo con las marcas del conflicto sin darme cuenta y lo vi hasta que lo abrí en GitHub. Por eso es importante revisar con `grep -r "<<<<<<<" .` antes de hacer `push`, como pide el punto de control.

También aprendí el flujo para contribuir a un proyecto ajeno: hacer un fork, conectar el original como `upstream`, trabajar en una rama propia y abrir un Pull Request. Y que las etiquetas (`tag`) sirven para marcar versiones y se tienen que subir aparte con `git push origin v1.0`. En varios pasos me equivoqué al escribir (`marge`, `pathspec`, `grep`) o me falló la conexión, y me quedó claro que hay que leer con calma los mensajes de error, porque casi siempre dicen qué corregir.
