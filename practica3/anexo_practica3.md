# Anexo: términos y herramientas investigadas (Práctica 3)

**Alumno:** José Miguel Arellano Santos
**Materia:** Fundamentos de Ingeniería de Software - Unidad 4

Este anexo reúne los términos y herramientas nuevos que aparecieron en la práctica 3 (stash, conflictos, colaboración, fork, Pull Request y etiquetas). Los conceptos básicos de Git que ya investigué en la práctica 1 (commit, staging, rama, HEAD, remote/origin, etc.) no se repiten aquí.

## Conceptos de Git

| Término | Explicación |
|---|---|
| **Stash** | Cajón temporal donde Git guarda los cambios que aún no tienen commit para dejar la carpeta limpia. Sirve para cambiar de rama o atender una urgencia sin hacer commit de trabajo incompleto. Cada cambio guardado se identifica como `stash@{0}`, `stash@{1}`, etc. Por defecto no guarda archivos nuevos sin seguimiento (*untracked*). |
| **Merge (fusión)** | Unir los cambios de una rama en la rama en la que estoy parado. |
| **Fast-forward** | Tipo de fusión que ocurre cuando la rama actual no tiene commits nuevos respecto a la otra; Git solo mueve el puntero hacia adelante y no crea un commit de fusión. Pasó al fusionar `corrige-readme` y `version-a`. |
| **Commit de fusión** | Commit especial con dos padres que se crea cuando se unen dos ramas que avanzaron por separado (como al resolver el conflicto de `version-b`). |
| **Conflicto de fusión (merge conflict)** | Situación en la que dos ramas cambian la misma parte del mismo archivo y Git no puede decidir cuál versión conservar. Se detiene y espera a que yo lo resuelva. |
| **Marcas de conflicto** | Líneas que Git escribe dentro del archivo en conflicto: `<<<<<<< HEAD` (inicio de mi versión actual), `=======` (separador) y `>>>>>>> nombre-rama` (fin de la versión que se fusiona). Hay que borrarlas al resolver. |
| **Unmerged paths** | Mensaje de `git status` que indica los archivos que siguen en conflicto y que todavía no se han resuelto. |
| **Rebase** | Otra forma de integrar cambios: en lugar de crear un commit de fusión, acomoda mis commits encima de los del remoto y deja un historial en línea recta. En la práctica usé `--no-rebase` para que se hiciera con merge. |
| **Push rechazado (fetch first)** | Error que da Git cuando intento subir y el remoto tiene commits que yo no tengo. Lo hace para no borrar el trabajo de otra persona. Se arregla trayendo primero los cambios con `git pull`. |
| **Remote-tracking branch (`origin/main`)** | Copia local, de solo lectura, que Git guarda de cómo estaba la rama en el remoto la última vez que se conectó. Se actualiza con `git fetch`. |
| **Clone** | Copia completa de un repositorio remoto (archivos e historial) en mi computadora, con `origin` ya configurado. |
| **Fetch vs pull** | `git fetch` solo descarga la información del remoto sin tocar mis archivos. `git pull` hace `fetch` y además integra los cambios en mi rama actual. |
| **Upstream** | Nombre que se usa por convención para el repositorio **original** cuando trabajo con un fork (`origin` es mi copia y `upstream` es el original). |
| **Etiqueta (tag)** | Marca con nombre sobre un commit concreto, normalmente para señalar una versión (`v1.0`). La **ligera** es solo un nombre; la **anotada** (`-a`) guarda además autor, fecha y mensaje. |

## Conceptos de GitHub

| Término | Explicación |
|---|---|
| **Fork** | Copia de un repositorio ajeno que se crea en mi propia cuenta de GitHub. Me permite hacer cambios aunque no tenga permiso de escritura en el original. Sigue enlazada al proyecto de origen ("forked from ..."). |
| **Pull Request (PR)** | Solicitud para que los cambios de una de mis ramas se incorporen en otra rama, normalmente del repositorio original. Permite que otras personas los revisen, comenten y los acepten. En mi PR #42534 apareció `Merge is blocked: User does not have push access`, porque solo quienes tienen permisos en el original pueden fusionarlo. |
| **Spoon-Knife** | Repositorio público de `octocat` (GitHub) hecho para que la gente practique forks y Pull Requests sin afectar proyectos reales. |
| **Compare & pull request** | Botón que GitHub muestra en mi fork después de subir una rama nueva, para abrir el Pull Request con unos clics. |
| **Sync fork** | Opción de GitHub para actualizar mi fork con los cambios del original. Hace lo mismo que `fetch upstream` + `merge upstream/main` + `push` desde la terminal. |
| **Tags (Releases)** | Sección de GitHub donde aparecen las etiquetas del repositorio, con enlaces para descargar el código en `zip` y `tar.gz`. |

## Comandos utilizados

| Comando | Qué hace |
|---|---|
| `git stash push -m "mensaje"` | Guarda los cambios sin commit en el stash con un nombre descriptivo. |
| `git stash list` | Muestra los cambios guardados en el stash. |
| `git stash pop` | Recupera lo último guardado en el stash y lo elimina de la lista (`git stash apply` lo recupera pero lo deja guardado). |
| `git switch <rama>` | Cambia a otra rama. |
| `git switch -c <rama>` | Crea una rama nueva y cambia a ella. |
| `git switch -C <rama>` | Crea la rama, o si ya existe la reinicia en el commit actual (se usó para `final`). |
| `git merge <rama>` | Fusiona la rama indicada en la rama actual. |
| `git merge --abort` | Cancela una fusión con conflictos y regresa todo al estado anterior. |
| `git log --oneline --graph` | Muestra el historial en una línea por commit y dibuja las ramas y fusiones. |
| `git log main..origin/main` | Muestra los commits que están en el remoto pero todavía no en mi rama local. |
| `git branch -d <rama>` | Borra una rama solo si ya fue fusionada (`-D` la borra aunque no lo esté). |
| `git clone <URL> <carpeta>` | Copia un repositorio remoto; el nombre de carpeta al final es opcional. |
| `git fetch` | Descarga los cambios del remoto sin aplicarlos. `git fetch upstream` lo hace con el repositorio original. |
| `git pull --no-rebase` | Trae los cambios del remoto y los integra usando merge. |
| `git push -u origin <rama>` | Sube una rama nueva a GitHub y la deja enlazada para usar solo `git push` después. |
| `git remote add upstream <URL>` | Agrega el repositorio original como un segundo remoto llamado `upstream`. |
| `git tag -a v1.0 -m "mensaje"` | Crea una etiqueta anotada con mensaje. |
| `git tag` | Lista las etiquetas del repositorio. |
| `git push origin v1.0` | Sube una etiqueta a GitHub (un `git push` normal no sube las etiquetas). |

## Herramientas y tecnologías

- **nano:** editor de texto sencillo para la terminal. Lo usé para borrar las marcas del conflicto. Se guarda con `Ctrl+O` y se sale con `Ctrl+X`.
- **sed:** programa que modifica texto desde la terminal. Con `sed -i.bak '1s/.*/texto nuevo/' archivo` reemplazo la línea 1 del archivo por otro texto; `-i.bak` edita el archivo directamente y deja una copia de respaldo `.bak` (que luego borré con `rm`).
- **grep:** busca texto dentro de archivos. `grep -r "<<<<<<<" .` busca de forma recursiva las marcas de conflicto en la carpeta actual; si no devuelve nada, no quedaron marcas. Debe llevar un espacio entre `-r` y el texto a buscar.
- **Operador `&&`:** une dos comandos y el segundo solo se ejecuta si el primero salió bien. Por eso, cuando falló `git add archivo2.md`, el `git commit` que venía después no se ejecutó.
- **SSH y `known_hosts`:** la primera vez que me conecto a GitHub por SSH, el equipo guarda la huella del servidor en el archivo `~/.ssh/known_hosts`. Por eso salió el aviso `Permanently added the ECDSA host key ... to the list of known hosts`; es normal. Salió con dos direcciones IP distintas porque GitHub usa varias.
- **Máquina virtual con dos carpetas del mismo repositorio:** para simular a una compañera usé dos clones de `practica-git` en carpetas diferentes (`practica-git` y `practica-git-companera`), cada uno actuando como una persona distinta que sube cambios a GitHub.
