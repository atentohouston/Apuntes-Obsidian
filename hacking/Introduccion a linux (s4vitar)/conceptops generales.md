## enviar el stder y stdout al /dev/null
cat /etc/hostsa &>/dev/null

## Descriptores de archivos

**Abre el archivo `file` en modo lectura y escritura usando el descriptor `3`**
exec 3<> file

**Enviamos el output del comando al descriptor de archivo 3.**
whoami >&3

**Cerrando el descriptor de archivo `3` para salida/escritura.**
exec 3>&-

**Hacer que el descriptor `8` sea una copia del descriptor `5`, apuntando al mismo destino de salida.**
exec 8>&5

**Copia el descriptor de archivo 5 al 6 y luego cierra el 5.**
exec 6>&5-

## Permisos de linux


## Privilegios especiales Capabilities
**Listar las capabilities del sistema**
getcap -r / 2>/dev/null
**hacer vulnerable el sistema para que con python se pueda escalar a root**
setcap cap_setuid+ep /usr/bin/python3.13
**quitar la capacidad especial**
setcap -r /usr/bin/python3.13

## tmux
**Crear sesion que se llame Academia**
tmux new -s Academia

## awk
**Imprime la segunda columna**
awk 'NF{print $2}'
**filtrar texto por columnas y sirve para imprimir (mostrar) la tercera columna**
![[Pasted image 20260515215157.png]]
**Sirve para quedarnos con el último argumento**
```
awk 'NF{print $NF}'
```
**Muestra la línea 2**
```
awk 'NR==2'
```
## sed
**Efectuar una sustitución de palabra**
sed 's/prueba/probando/'
**Efectuar una sustitución de palabra en varias coincidencias**
sed 's/prueba/probando/g'
![[Pasted image 20260519161924.png]]
## tr
**El comando `tr -d` sirve para eliminar (borrar) caracteres específicos de un texto o de la salida de otro comando. La letra `-d` viene de _delete_ (eliminar).
Eliminar los espacios.**
```
tr -d ' '
```

## sponge
![[Pasted image 20260516122124.png]]

## 7z
**Listar lo que vamos a descomprimir**
![[Pasted image 20260516122742.png]]

## mktemp
**Crear un directorio temporal de trabajo**
![[Pasted image 20260516215537.png]]

## diff
**se emplea para ver la diferencia que entre un archivo y otro**
![[Pasted image 20260517092520.png]]

## bash -p 
**un binario SUID ejecuta bash -p, la shell puede conservar permisos elevados.**
./bandit20-do bash -p

## git
**Git se usa para ver el historial de commits de un repositorio.**
git log
**en Git se usa para ver el contenido detallado de un objeto de Git, normalmente un commit.**
git show adc7f885a129baee883058b8a870739489f80194
**en Git sirve para ver todas las ramas (branches) del repositorio, tanto locales como remotas.**
git branch -a
**en Git sirve para cambiarte a la rama llamada `dev` dentro de un repositorio.**
git checkout dev
**`git tag` en Git sirve para marcar puntos específicos en el historial del repositorio**.**
git tag
**`git show secret` en Git sirve para mostrar el contenido de un objeto llamado `secret` dentro del repositorio**.
git show secret
**`git add -f key.txt` en Git sirve para añadir el archivo forzadamente al área de staging, incluso si Git normalmente lo ignoraría.**
git add -f key.txt
**`git commit -m "creamos un nuevo archivo"` en Git sirve para guardar un cambio en el historial del repositorio con un mensaje incluido.**
git commit -m "creamos un nuevo archivo"
**`git push -u origin master` en Git sirve para subir tus commits al repositorio remoto y además **dejar configurado el seguimiento de la rama**.**
git push -u origin master
**Esos comandos sirven para decirle a Git quién eres cuando haces commits**.**
![[Pasted image 20260518131304.png]]
**¿Con qué comando puedo ver los usuarios conectados a mi máquina?**
who

![[Pasted image 20260518142849.png]]
![[Pasted image 20260518142929.png]]
**usermod 👉 Se usa para **modificar un usuario existente**.
![[Pasted image 20260518143212.png]]
**Le dice a `curl` que haga una petición HTTP usando el método `GET`, o sea, pedir información a un servidor.**
```
curl -X GET
```

## grep
**El parámetro `-A 10` (que viene de _After_, es decir, "después") le dice a `grep` que cuando encuentre la línea que coincide con tu búsqueda, no se limite a mostrar solo esa línea, sino que también imprima las 10 líneas que le siguen hacia abajo.
![[Pasted image 20260519160651.png]]

## watch
**muestra y actualiza cada 0.5 segundos las conexiones TCP activas del sistema.**
```
watch -n 0.5 "ss -tn state established"
```

## bc
**Resolver operaciones matematicas**
```
echo 2+4 | bc
```

## instalar **VMware Tools** en Kali. Eso habilita el portapapeles compartido entre tu máquina host y la virtual.

```
sudo apt install open-vm-tools open-vm-tools-desktop -y
```

```
reboot
```

**Levantar servidor smb rapido**
```
impacket-smbserver smbfolder $(pwd) -smb2support
```
