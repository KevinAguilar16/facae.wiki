Se utilizó el Rositorio Github para compartir el proyecto, un repositorio en Github puede contener varias ramas es decir copias del proyecto, donde la copia principal le da el nombre de **main**,   este proyecto se gestionaba desde las máquinas locales mediante el comando git.
### Comando para clonar el repositorio localmente.
El primer comando que debía ejecutar los colaboradores en su máquina local es.
```
git clone <repo>
```
Este comando crea un repositorio de forma local, y por defecto crea solo una rama la cual la llama **origin**

Cuado ya se tiene todos los archivos clonados en el hosting local, se pueden hacer modificación y verificar estas modificaciones en el navegador, claro que previamente tuvo que haberse convertidos la maquina en un servidor web, para los usuarios de windows necesariamente tenian que haber instalado el xampp.

Después de hacer las modificaciones requeridas, las secuencia de comandos par actualizar el repositorio GitHub en la nube es la siguiente:

```
git status       //Este comando permite verificar cuales son los cambios
git add .        //Este comando permite sumar los cambios a la rama local (origin)
git commit -m <Mensaje>  // Este mando permite colocar un comentario sobre lo que se realizo
git push origin main    // Este comando permite hacer mesclar los cambio a la rama remota
```

## Quienes estan contribuyendo con el proyecto
Para saber quienes estan contribuyendo en las actualizaciones del proyecto utilizamos el siguiente comanto git:
```
git log --format='%aN' | sort -u 
```

La salida sería:

```
Damaris
educaysoft
Kevin Aguilar
KevinAguilar16
Stalin Francis
Stalin Francis Quinde
```
## Que tanto ha trabajado cada colaborador
Si se quiere saber la cantidad de actualizaciones que ha realizado cada colaborador en el proyecto se utiliza el comando Git siguinte:
```
git shortlog -sn
```
La salida seria:
```
 41  Stalin Francis
 28  Stalin Francis Quinde
 26  KevinAguilar16
 24  educaysoft
  6  Kevin Aguilar
  2  Damaris
```

## Detalle del trabajo relizado por colaborador
Si se quiere saber detalles como lineas sumadas, modificadas, borradas se utiliza el siguiente comando git:

```
git log --author="Damaris" --pretty=tformat: --numstat | awk '{inserted+=$1; deleted+=$2; delta+=$1-$2; ratio=deleted/inserted} END {printf "Commit stats:\n- Lines added (total)....  %s\n- Lines deleted (total)..  %s\n- Total lines (delta)....  %s\n- Add./Del. ratio (1:n)..  1 : %s\n", inserted, deleted, delta, ratio }' -

```

La salida a esta consulta  es:
```
Commit stats:
- Lines added (total)....  389
- Lines deleted (total)..  48
- Total lines (delta)....  341
- Add./Del. ratio (1:n)..  1 : 0.123393
```

## Resolución de conflictos


Un caso muy frecuente es cuando se clona el repositorio para realizar alguna actualización en un archivo específico, pero después de hacer la clonación a la máquina local, uno de los colaboradores también realiza al mismo tiempo una actualización al mismo archivo, esto resulta en un conflicto que se detectará cuando se realiza el  `git pull` previa al `git push` para actualiar el respositorio remoto, y esto se debe a que Github no puede tomar dicisiones por si sola en cuanto a cual de las versiones de los archivos dejar y cual eliminar y que que no puede mesclar las dos actualaciones.

Una solución valida es la siguiente:

```
git stash
git pull --rebase origin main
git stash pop
```  

El comando `git stash` almacena temporalmente (o guarda en un stash) los cambios que hayas efectuado en el código en el que estás trabajando para que puedas trabajar en otra cosa y, más tarde, regresar y volver a aplicar los cambios más tarde. Guardar los cambios en stashes resulta práctico si tienes que cambiar rápidamente de contexto y ponerte con otra cosa, pero estás en medio de un cambio en el código y no lo tienes todo listo para confirmar los cambios.
