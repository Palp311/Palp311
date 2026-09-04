# Actividad Clase 04: Mi Primer Repositorio Remoto (`hello-world`) y Memes de Git
**Estudiante:** Paul Alexis Lopez-Perez (Usuario GitHub: [`Palp311`](https://github.com/Palp311))  
**Curso:** Visualización de Datos (AGP3141)  
**Fecha:** Septiembre 2026  

---

## 1) Parte A: `hello-world` — Mi primer repositorio local-remoto

### Enlace al Repositorio Remoto
* **URL en GitHub:** [https://github.com/Palp311/hello-world](https://github.com/Palp311/hello-world)
* **Host Remoto SSH configurado:** `git@github-palp311:Palp311/hello-world.git`

### Paso a paso ejecutado en la terminal

Siguiendo las instrucciones de la clase, el flujo de trabajo implementado fue:

1. **Creación del repositorio remoto en GitHub:**
   - Se creó el repositorio público llamado `hello-world` bajo la cuenta [`Palp311`](https://github.com/Palp311).
   - Se inicializó con un `README.md` base.

2. **Clonación local en mi equipo:**
   ```bash
   cd ~/Documents
   git clone git@github-palp311:Palp311/hello-world.git
   cd hello-world
   ```

3. **Configuración de autoría local (exclusiva para este repositorio):**
   Para respetar la cuenta secundaria del curso sin alterar las credenciales globales del sistema:
   ```bash
   git config user.name "Palp311"
   git config user.email "chander311@gmail.com"
   ```

4. **Creación del Proyecto RStudio (`.Rproj`) y estructura reproducible:**
   Para trabajar de forma estándar en RStudio con entorno controlado:
   - Se generó `hello-world.Rproj` y `.gitignore`.
   - Se crearon las carpetas `scripts/`, `data/` y `figures/`.
   - Se añadió un script de prueba reproducible en [`scripts/01_hello_world.R`](https://github.com/Palp311/hello-world/blob/main/scripts/01_hello_world.R).

5. **Modificación del archivo `README.md`:**
   Se editó el archivo documentando la estructura del proyecto en R, la presentación personal, el contexto del curso, la reflexión sobre *Code Club* (Riffomonas Project) y los memes de Git.

6. **Primer ciclo de control de versiones (`add` → `commit` → `push`):**
   ```bash
   # Añadir todos los componentes creados al staging
   git add .

   # Crear commit semántico
   git commit -m "feat: configurar proyecto de RStudio (hello-world.Rproj), scripts y documentacion con memes de Git"

   # Enviar cambios a la rama principal en GitHub
   git push origin main
   ```

---

## 2) Parte B: Memes de Git / GitHub y Reflexión Didáctica

Los memes en informática no son solo humor: son la condensación gráfica de los momentos de frustración, alivio y aprendizaje por los que todos los científicos y programadores transitamos al adoptar herramientas de control de versiones.

### Meme 1: El clásico de xkcd (#1597: "Git")
![xkcd Git](https://imgs.xkcd.com/comics/git.png)  
*(Fuente: [xkcd.com/1597](https://xkcd.com/1597/))*

* **¿Por qué es genial y qué nos enseña?**  
  Randall Munroe resume a la perfección la experiencia de cualquier estudiante o científico que se enfrenta a Git por primera vez: la teoría formal nos dice que es un *modelo abstracto y elegante de grafos acíclicos dirigidos (DAG)*, pero en la práctica diaria muchos memorizamos un puñado de comandos mágicos (`status`, `add`, `commit`, `push`), y ante un conflicto complejo de merge, la tentación de "guardar los archivos en otra carpeta, borrar el repo y clonar de cero" es universal. Aprender a entender qué hace cada comando es el paso que nos convierte en usuarios seguros.

---

### Meme 2: En caso de incendio (Prioridades del Programador)
```text
           ┌──────────────────────────────┐
           │       IN CASE OF FIRE 🔥      │
           │                              │
           │  1. git add .                │
           │  2. git commit -m "Fire!"    │
           │  3. git push origin main     │
           │  4. Leave building           │
           └──────────────────────────────┘
```
<div align="center">
  <img src="https://images.devopsreactions.com/2014/07/04.jpg" alt="In case of fire" width="420" onerror="this.onerror=null; this.src='https://media.giphy.com/media/unQ3IJU2RG7DO/giphy.gif';" />
</div>

* **¿Por qué es genial y qué nos enseña?**  
  Representa con humor negro la mayor tranquilidad que otorga GitHub: **el respaldo remoto e inmutable**. Si tu computadora portátil se rompe, se moja o se quema, tu código, tus figuras y tus pipelines reproducibles están a salvo en la nube con todo su historial preservado.

---

### Meme 3: La evolución del archivo final (Antes de Git vs. Después de Git)

| Modo Tradicional (Caos de Archivos) | Flujo Moderno con Git |
| :--- | :--- |
| `grafico_dispersion_v1.R` | `git commit -m "feat: script inicial de dispersion"` |
| `grafico_dispersion_v2.R` | `git commit -m "style: aplicar paleta viridis"` |
| `grafico_dispersion_final.R` | `git commit -m "fix: corregir unidades en eje Y"` |
| `grafico_dispersion_final_corregido.R` | `git commit -m "docs: documentar parametros"` |
| `grafico_dispersion_final_ESTE_SI.R` | `git tag v1.0.0-paper` |
| `grafico_dispersion_definitivo_por_favor.R` | *(Historial limpio, auditable y sin duplicar archivos)* |

* **¿Por qué es genial y qué nos enseña?**  
  Todo tesista o investigador ha caído en la trampa de crear decenas de archivos con sufijos `_final_v2_revisado`. Git nos enseña que el nombre del archivo debe ser **único y permanente**, mientras que las versiones en el tiempo viven en el registro de commits.

---

### Meme 4: "I have no idea what I'm doing, so `git push --force`"
<div align="center">
  <img src="https://media.giphy.com/media/QMHoU66sBXCAU/giphy.gif" alt="This is fine" width="400" />
</div>

* **¿Por qué es genial y qué nos enseña?**  
  El mítico meme del perro en la habitación en llamas tomándose una taza de café (*"This is fine"*) refleja el momento en que alguien se topa con un conflicto de ramas y, en lugar de analizar el diff, ejecuta un forzado (`--force`), reescribiendo la historia y desincronizando a todos los colaboradores del equipo. Nos recuerda la regla de oro: *en repositorios compartidos, la fuerza nunca es la solución; el diálogo y la resolución de conflictos sí.*

---

## 3) Reflexión: Riffomonas Project, Pat Schloss y la Ciencia Reproducible

La mención al trabajo de **Pat Schloss (Riffomonas Project / Code Club)** es sumamente acertada para nuestro curso:
- Como creador de herramientas bioinformáticas consagradas como *mothur*, Schloss ha demostrado que la **investigación reproducible no es un lujo técnico, sino un deber metodológico**.
- Implementar la dinámica de **Code Club** (similar a un Journal Club, pero revisando código, refactorización y visualizaciones en equipo) transforma la soledad de programar en un proceso colaborativo donde los errores son oportunidades de aprendizaje.
- Para proyectos multi-ómicos o análisis agronómicos complejos (como los que desarrollo en trigo candeal bajo estrés térmico), adoptar Git desde el primer día garantiza que cualquier revisor o colega pueda clonar el repositorio y regenerar exactamente la misma figura científica sin ambigüedades.
