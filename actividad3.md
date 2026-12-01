# Práctica Avanzada de Control de Versiones con Git y GitHub

**Materia** fundamentos de software  
**Alumno:** Acevedo Yañez Christian Xavier  
**Fecha:** 1 diciembre  de 2026 
**profesor:** Diego Alberto Bollas Paredes

---

## Introducción

El control de versiones es una herramienta fundamental en el desarrollo de software moderno, permitiendo rastrear cambios, colaborar en equipo sin sobrescribir el trabajo de otros y mantener un historial íntegro del código fuente. 

En esta práctica se exploran flujos de trabajo intermedios y avanzados utilizando **Git** en entornos locales (Linux/Bash) y **GitHub** como plataforma de alojamiento remoto. A lo largo del documento se detallan los procedimientos realizados para el guardado temporal de cambios (*stashing*), creación y fusión de ramas (*branching* y *merging*), resolución manual de conflictos, simulación de trabajo colaborativo, contribución a proyectos externos mediante *forks* y la gestión de versiones estables mediante etiquetas (*tags*).

---

## Desarrollo

### 1. Sincronización inicial y uso de `git stash`

Se inició ingresando al directorio local del proyecto, verificando la rama `master` y descargando los últimos cambios remotos mediante `git pull` (fast-forward). Posteriormente, se simuló un trabajo incompleto en `pendientes.md` y se utilizó `git stash` para guardar temporalmente dichos cambios sin hacer *commit*, permitiendo cambiar a una nueva rama (`corrige-readme`) para atender una tarea urgente y luego recuperar el borrador.

```bash
cd practica-git
git switch master
git pull
echo "- Tarea a medias (borrador)" >> pendientes.md
git stash push -m "borrador de tareas"
git stash list

# Creación de rama para tarea paralela
git switch -c corrige-readme
echo "Autor: TU NOMBRE" >> README.md
git add README.md
git commit -m "Agrega autor al README"

# Fusión en master y recuperación del stash
git switch master
git merge corrige-readme
git stash pop
git add .
git commit -m "Agrega tarea pendiente"
git push
```

**Resultados obtenidos:**
* Se descargó el archivo `github.md` (298 inserciones) mediante *fast-forward*.
* El comando `git stash push` limpió el directorio de trabajo dejando el borrador almacenado en `stash@{0}`.
* Tras fusionar `corrige-readme` en `master`, `git stash pop` restauró exitosamente la línea `- Tarea a medias (borrador)` en `pendientes.md` y eliminó la referencia del *stash*.
* Se subieron los commits `1d1fb68` y `04d6df9` al repositorio remoto.

> *[Espacio para captura de pantalla: Ejecución de `git stash list`, `git stash pop` y estado del repositorio]*

---

### 2. Creación de ramas y resolución de conflictos de fusión

Para comprender el manejo de conflictos cuando dos ramas modifican la misma línea de un archivo, se crearon las ramas `version-a` y `version-b` a partir de `master`, alterando el encabezado de `pendientes.md` en ambas.

```bash
# Rama version-a
git switch -c version-a
sed -i.bak '1s/.*/# Lista de pendientes (versión A)/' pendientes.md && rm pendientes.md.bak
git add pendientes.md
git commit -m "Cambia título a versión A"

# Rama version-b
git switch master
git switch -c version-b
sed -i.bak '1s/.*/# Pendientes del proyecto (versión B)/' pendientes.md && rm pendientes.md.bak
git add pendientes.md
git commit -m "Cambia título a versión B"

# Fusión y generación de conflicto
git switch master
git merge version-a
git merge version-b
```

Al intentar fusionar `version-b`, Git detuvo el proceso indicando un conflicto en `pendientes.md`:

```text
<<<<<<< HEAD
# Lista de pendientes (versión A)
=======
# Pendientes del proyecto (versión B)
>>>>>>> version-b
```

Se editó el archivo manualmente con `nano`, se eliminaron las ramas temporales y se subió la resolución:

```bash
nano pendientes.md
git add pendientes.md
git commit -m "Resuelve conflicto de título en pendientes"
git log --oneline --graph
git branch -d version-a version-b
git push
```

**Resultados obtenidos:**
* Se generó el commit de fusión `09c0711` uniendo las historias divergentes de `version-a` (`00b7e9b`) y `version-b` (`d11f12a`).
* El grafo de commits mostró correctamente la bifurcación y posterior unión de ambas ramas antes de ser eliminadas localmente.

> *[Espacio para captura de pantalla: Salida de `git log --oneline --graph` mostrando la resolución del conflicto]*

---

### 3. Simulación de trabajo colaborativo remoto

Se simuló la interacción entre dos desarrolladores clonando un segundo repositorio (`practica3.git`) en una carpeta paralela (`practica-git-companera`) para realizar aportes simultáneos.

```bash
# Repositorio de la compañera
git clone https://github.com/xavi265/practica3.git practica-git-companera
cd practica-git-companera
echo "- Revisar documentación de GitHub" >> pendientes.md
git add .
git commit -m "Compañera: agrega tarea de documentación"
git push

# Segundo aporte de la compañera
echo "- Tarea de la compañera 2" >> pendientes.md
git add . && git commit -m "Compañera: tarea 2" && git push

# Aporte en repositorio principal
cd ../practica-git
echo "- Tarea mía 2" >> pendientes.md
git add . && git commit -m "Agrega mi tarea 2"
git push
```

**Resultados obtenidos:**
* Se inicializó la rama `main` en `practica3.git` con los commits `5953564` y `418ee3c`.
* En `PracticaDeGithub-` se registró el commit `9702156` sobre la rama `master`.

---

### 4. Flujo de contribución Open Source (Fork y Upstream)

Se clonó un *fork* del repositorio `Spoon-Knife` vía HTTPS (tras detectar que la clave SSH pública no estaba configurada en el entorno) y se configuró el repositorio original (`octocat/Spoon-Knife`) como `upstream`.

```bash
git clone https://github.com/xavi265/Spoon-Knife.git
cd Spoon-Knife
git remote add upstream https://github.com/octocat/Spoon-Knife.git
git remote -v

# Creación de rama de contribución
git switch -c mi-primera-contribucion
echo "Hola, soy TU NOMBRE y estoy practicando Git" > saludo.txt
git add saludo.txt
git commit -m "Agrega saludo de práctica"
git push -u origin mi-primera-contribucion

# Sincronización con upstream
git fetch upstream
```

**Resultados obtenidos:**
* Se vincularon correctamente los remotos `origin` (fork personal) y `upstream` (repositorio original).
* Se publicó la rama `mi-primera-contribucion` (`c920438`), quedando lista en GitHub para abrir un *Pull Request*.
* Al ejecutar `git fetch upstream`, se descubrió que la rama principal del proyecto original se denomina `main` y no `master`.

> *[Espacio para captura de pantalla: Salida de `git remote -v` y enlace de Pull Request generado en terminal]*

---

### 5. Etiquetado de versiones (Tags) y flujo final de ramas

Finalmente, se practicó la creación de etiquetas anotadas y ligeras, además de un flujo completo de desarrollo en una rama `final`, resolución de conflictos mediante estrategia *ort*, y atención de un *hotfix* (`urgente.txt`) en `master`.

```bash
# Creación de etiqueta anotada v1.0
git tag -a v1.0 -m "Primera versión estable"
git push origin v1.0

# Trabajo en rama final y conflicto controlado
cd ..
git checkout -b final
nano archivo1.txt && git add archivo1.txt && git commit -m "Editar archivo1"
nano archivo2.txt && git add archivo2.txt && git commit -m "Editar archivo2"
nano archivo3.txt && git add archivo3.txt && git commit -m "Editar archivo3"

git checkout master
git checkout -b conflicto
nano archivo1.txt && git add archivo1.txt && git commit -m "Cambio en rama conflicto en archivo1"

git checkout final
git merge conflicto

# Uso de stash para atender urgente.txt en master
echo "trabajo pendiente sin guardar" >> archivo2.txt
git stash
git checkout master
nano urgente.txt && git add urgente.txt && git commit -m "Fix urgente en master"

# Retorno a final, subida de ramas y creación de tag v1.1
git checkout final
git stash pop
git push -u origin final
git push origin master
git tag v1.1
git push origin v1.1
```

**Resultados obtenidos:**
* Se publicaron las etiquetas `v1.0` y `v1.1` en sus respectivos repositorios remotos.
* Se aplicó el *hotfix* `84c33c9` directamente en `master` sin perder el trabajo no confirmado en `final` gracias a `git stash`.
* Nota técnica: Al intentar volver a `master` al final con cambios sin confirmar en `archivo2.txt`, Git protegió el directorio de trabajo abortando el cambio de rama (`error: Your local changes... would be overwritten`), demostrando sus mecanismos de seguridad integrados.

> *[Espacio para captura de pantalla: Lista de tags y ramas publicadas en GitHub]*

---

## Conclusiones

La ejecución de esta práctica permitió consolidar el dominio de herramientas esenciales de Git más allá de los comandos básicos. Se comprobó que el uso de ramas aisladas (`switch -c` / `checkout -b`) junto con el almacenamiento temporal (`git stash`) garantiza un flujo de trabajo limpio y seguro ante interrupciones o tareas urgentes. Asimismo, comprender la estructura de los marcadores de conflicto (`<<<<<<<`, `=======`, `>>>>>>>`) y la diferencia entre remotos (`origin` y `upstream`) resulta indispensable para colaborar eficazmente en proyectos de software reales y evitar la pérdida de código.

---

## Anexo: Investigación de Términos y Herramientas

Durante el desarrollo de la práctica surgieron conceptos, mensajes del sistema y herramientas de línea de comandos que se detallan a continuación:

1. **`git stash` (Almacenamiento temporal):**
   Es una pila (*stack*) local donde Git guarda temporalmente las modificaciones realizadas en el directorio de trabajo y en el área de preparación (*staging*) que aún no están listas para un *commit*. Permite cambiar de rama con un árbol de trabajo limpio y recuperar los cambios posteriormente mediante `git stash pop` (aplica y borra el registro) o `git stash apply` (aplica y conserva el registro).

2. **Estrategia de fusión `'ort'` (*Ostensibly Recursive's Twin*):**
   Es el algoritmo de fusión (*merge*) predeterminado en las versiones modernas de Git (reemplazando al antiguo algoritmo `recursive`). Es significativamente más rápido y preciso al detectar renombramientos de archivos y resolver historiales complejos con múltiples ancestros comunes.

3. **Ramas divergentes (*Divergent Branches*):**
   Ocurre cuando la rama local y la rama remota tienen historiales que han avanzado por separado (ambas tienen *commits* que la otra no posee). Git solicita definir una política de reconciliación (`merge`, `rebase` o `ff-only`) antes de integrar los cambios con `git pull`.

4. **`upstream` vs `origin`:**
   * **`origin`:** Es el alias predeterminado que apunta al repositorio remoto propio (ya sea creado desde cero o un *fork* en nuestra cuenta de GitHub).
   * **`upstream`:** Es una convención utilizada para nombrar el remoto que apunta al repositorio original del cual se hizo un *fork*, permitiendo descargar actualizaciones del proyecto madre.

5. **Etiquetas anotadas vs. Etiquetas ligeras (`git tag`):**
   * **Etiqueta ligera (`git tag v1.1`):** Es simplemente un puntero fijo a un *commit* específico.
   * **Etiqueta anotada (`git tag -a v1.0 -m "..."`):** Se almacena como un objeto completo en la base de datos de Git; incluye el nombre del creador, correo, fecha, mensaje de lanzamiento y puede firmarse criptográficamente (GPG), siendo el estándar recomendado para *releases*.

6. **Herramienta `sed` con respaldo (`sed -i.bak`):**
   `sed` (*Stream Editor*) es una utilidad de Unix/Linux para filtrar y transformar texto sin abrir un editor interactivo. El parámetro `-i.bak` edita el archivo directamente (*in-place*) creando previamente una copia de seguridad con extensión `.bak`.

7. **Autenticación SSH vs. HTTPS (`Permission denied (publickey)`):**
   Al intentar clonar mediante `git@github.com:...`, Git utiliza el protocolo SSH, el cual requiere un par de claves criptográficas (pública y privada) vinculadas a la cuenta de GitHub. Al no existir dicha clave en el sistema, el servidor rechaza la conexión, requiriendo el uso del protocolo HTTPS con credenciales de usuario o un *Personal Access Token* (PAT).

---

## Enlace al Repositorio de GitHub


* **Repositorio secundario (simulación colaborativa):** [https://github.com/xavi265/practica3](https://github.com/xavi265/practica3)
* **Fork de contribución:** [https://github.com/xavi265/Spoon-Knife](https://github.com/xavi265/Spoon-Knife)