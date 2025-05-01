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
