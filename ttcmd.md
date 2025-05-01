```
alias ttcmd="echo '' | fzf -q '$*' --prompt '│ ' --pointer '― ' --preview-window=up:99% --preview='eval {q}'"
```

## ¿Qué hace el alias en conjunto?

El alias ```ttcmd``` lanza ```fzf``` sin elementos para seleccionar, utilizando la barra de búsqueda de ```fzf``` como un lugar para escribir comandos de shell. Cualquier argumento que pases a ```ttcmd``` se usará como el texto inicial en esa barra de búsqueda.

Lo crucial es que, mientras escribes o editas un comando en la barra de búsqueda de ```fzf```, ```eval {q}``` lo ejecuta inmediatamente y muestra su salida en la gran ventana de vista previa superior.

## Caso de uso:

Es una herramienta fantástica para:
* Probar comandos rápidamente: Escribe un comando y ve su salida al instante sin ejecutarlo realmente en tu shell principal ni ensuciar tu historial de inmediato.
* Exploración interactiva: Modifica un comando y observa cómo cambia su salida en tiempo real.
* Comprobación de sintaxis/efecto: Útil para comandos complejos o para asegurarte de que hacen lo que esperas antes de ejecutarlos "de verdad".

Básicamente, convierte ```fzf``` en un entorno interactivo de prueba de comandos con vista previa en vivo. Al presionar Enter en ```fzf```, como no hay nada que seleccionar, probablemente simplemente saldrá de ```fzf``` sin ejecutar el comando final en el shell padre (la ejecución ocurre solo para la vista previa vía ```eval```).

## Análisis de sus componentes:
1. ```alias ttcmd="..."```: Define un alias llamado ```ttcmd```. Cuando se escribe ```ttcmd``` seguido de argumentos en la terminal Zsh, se sustituirá por el comando completo entre comillas.
2. ```echo ''```: Este comando simplemente imprime una línea vacía en la salida estándar (stdout).
3. ```|```: El operador de tubería (pipe). Redirige la salida estándar del comando anterior (```echo ''```) para que sea la entrada estándar (stdin) del siguiente comando (```fzf ...```).
4. ```fzf ...```: Invoca al buscador difuso ```fzf```. Normalmente, ```fzf``` leería líneas de su entrada estándar para presentarlas como opciones seleccionables. Sin embargo, aquí solo recibe una línea vacía de echo '', por lo que no habrá elementos para seleccionar. El propósito aquí es diferente.
5. ```-q '$*'```:
* ```-q``` (o ```--query```): Esta opción de ```fzf``` pre-rellena el campo de búsqueda con el texto proporcionado.
* ```'$*'```: Este es el quid de cómo se pasan los argumentos. 
    
> *  ```$*```: En Zsh (y Bash), dentro de comillas dobles (```"..."```) como las que definen el alias, $* se expande a todos los argumentos pasados al alias (o función), unidos en una sola cadena, separados por el primer carácter de la variable ```IFS``` (normalmente un espacio).
> * Las comillas simples (```'...'```) alrededor de ```$*``` aseguran que, después de la expansión de ```$*``` por el shell, la cadena resultante se pase a ```fzf``` como un único argumento para la opción ```-q```, incluso si contiene espacios.
> * Ejemplo: Si ejecutas ```ttcmd ls -l /home```, el shell expandirá ```$*``` a ```"ls -l /home"```. Entonces, ```fzf``` se iniciará con ```ls -l /home`` ya escrito en su barra de búsqueda.

6. ```--prompt '│ '```: Personaliza el indicador (prompt) que muestra ```fzf``` a la izquierda de la barra de búsqueda. En este caso, será una barra vertical (```│```) seguida de un espacio.
7. ```--pointer '― '```: Personaliza el carácter que señala la línea "seleccionada" (aunque aquí no hay líneas seleccionables). Se usará un guion largo (―) seguido de un espacio.
8. ```--preview-window=up:99%```: Configura la ventana de vista previa (preview) de fzf.
* ```up```: La posiciona en la parte superior de la pantalla.
* ```99%```: Hace que ocupe el 99% de la altura de la terminal, dejando muy poco espacio para la lista de selección (que de todos modos está vacía).
9. ```--preview='eval {q}'```: Esta es la parte más importante y la que define la funcionalidad principal.
* ```--preview```: Especifica un comando que fzf ejecutará para generar el contenido de la ventana de vista previa.
* ```{q}```: Es un marcador de posición especial de ```fzf``` que se reemplaza dinámicamente por el contenido actual de la barra de búsqueda (la query).
* ```eval```: Es un comando incorporado del shell que toma una cadena como argumento y la ejecuta como si fuera un comando del shell.
* ```eval {q}```: Significa: "Toma lo que el usuario esté escribiendo en la barra de búsqueda de fzf (```{q}```) y ejecútalo como un comando (```eval``). La salida de ese comando se mostrará en la ventana de vista previa".