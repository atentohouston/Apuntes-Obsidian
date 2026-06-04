
## Capitulo 1

**Bspwm (Binary Space Partitioning Window Manager)**

Bspwm es un gestor de ventanas que utiliza la técnica de partición binaria del espacio para organizar las ventanas en el escritorio. Es conocido por su simplicidad y eficiencia, ya que se configura y se controla exclusivamente a través de scripts y comandos en la terminal. Bspwm no maneja teclados ni otros dispositivos de entrada por sí mismo, sino que delega esta tarea a otras herramientas, lo que permite una mayor personalización y flexibilidad.

Cada ventana se organiza automáticamente de manera que ocupe un área divisoria del espacio disponible en el escritorio, optimizando el uso del espacio y facilitando la navegación entre diferentes aplicaciones y documentos abiertos.

**Sxhkd (Simple X Hotkey Daemon)**

Sxhkd es un demonio de teclas de acceso rápido para sistemas X Window. Funciona en conjunto con gestores de ventanas como Bspwm y permite a los usuarios asignar acciones a combinaciones de teclas y botones del mouse. Su configuración se realiza a través de un archivo de texto plano, donde el usuario define las combinaciones de teclas y las acciones correspondientes que se deben ejecutar. Sxhkd es altamente configurable y ligero, diseñado para ser rápido y eficiente en el manejo de eventos de entrada, lo que lo hace ideal para entornos donde los recursos del sistema son limitados o cuando se busca una experiencia de usuario altamente personalizable y controlada.

Ambos programas son muy populares en la comunidad de entusiastas de Linux que prefieren un entorno de escritorio altamente personalizable y orientado al uso de teclado.

==Antes de copiar y pegar los comandos en este Apunte mirar bien los comandos sobre todo las rutas aquí están especificadas en español (ojo)==

**Instalación y configuración de Bspwm y Sxhkd:**

```
sudo apt install build-essential git vim libxcb1-dev libxcb-util0-dev libxcb-ewmh-dev libxcb-randr0-dev libxcb-icccm4-dev libxcb-keysyms1-dev libxcb-xinerama0-dev libxcb-xkb-dev libasound2-dev libxcb-xtest0-dev libxcb-shape0-dev
```
**Posteriormente, aplicaremos una actualización del sistema con el comando 'apt update' y 'apt upgrade'. Acto seguido, tenéis que dirigiros a la carpeta de descargas de vuestro equipo y descargar los proyectos 'bswpm' y 'sxhkd' con los siguientes comandos:**

```
git clone https://github.com/baskerville/bspwm.git
```
```
git clone https://github.com/baskerville/sxhkd.git
```
==Para instalar cada uno de estos, lo que debéis hacer es meteros en ambos directorios por separado y ejecutar los comandos 'make' y 'sudo make install'.==
```
make
```
```
sudo make install
```
**Crea las carpetas de configuración para bspwm (gestor de ventanas) y sxhkd (gestor de atajos de teclado) dentro de `~/.config/`.**
```
mkdir ~/.config/{bspwm,sxhkd}
```

```
cp /home/magnetist/Descargas/bspwm/examples/bspwmrc ~/.config/bspwm/
cp /home/magnetist/Descargas/bspwm/examples/sxhkdrc ~/.config/sxhkd/
```

**Instalar kitty**
```
sudo apt install kitty
```
**Configurar atajos de teclado**
```
nano ~/.config/sxhkd/sxhkdrc
```
Poner la ruta absoluta de kitty en  el atajo de teclado windows + enter (terminal emulator) como en la captura acontinuación.
![[Pasted image 20260524010706.png]]
Luego buscamos el atajo para reiniciar bspwm (quit/restart bspwm) y cambiamos la tecla alt por shift como en la foto
![[Pasted image 20260524101426.png]]
Se cambia el atajo close and kill (para matar procesos) se cambia la w por la q como en la foto
![[Pasted image 20260524101738.png]]
Tambien cambiamos el atajo focus the node in the given direction (para cambiar de ventana) lo ponemos como en la foto a continuación.
![[Pasted image 20260524103137.png]]
Buscams el atajo preselect  the direction (es para previsualizar las ventanas) lo dejamos con en la foto.
![[Pasted image 20260524103648.png]]
Buscamos el atajo cancel the preselection for the focused node (es para cancelar la previsualizacion de ventanas) lo dejamos como en la imagen.
![[Pasted image 20260524104210.png]]
Ahora buscamos move/resize y quitamos los siguientes atajos:
![[Pasted image 20260524104651.png]]
Una vez que quietemos esos 2 atajos deberia verse como en la foto a continuación.
![[Pasted image 20260524104805.png]]
Ahora en el atajo move a floating window (para mover la ventana ) lo dejamos como en la foto.
![[Pasted image 20260524105139.png]]
Ahora hay que crear un atajo que nos permite cambiar el tamaño de una ventana pero primero se debe hacer lo siguiente
```
mkdir /home/magnetist/.config/bspwm/scripts
nano /home/magnetist/.config/bspwm/scripts/bspwm_resize
```
Ahora dentro de nuestro archivo creado (bspwm_resize) añadimos lo siguiente:
```
#!/usr/bin/env dash

if bspc query -N -n focused.floating > /dev/null; then
	step=20
else
	step=100
fi

case "$1" in
	west) dir=right; falldir=left; x="-$step"; y=0;;
	east) dir=right; falldir=left; x="$step"; y=0;;
	north) dir=top; falldir=bottom; x=0; y="-$step";;
	south) dir=top; falldir=bottom; x=0; y="$step";;
esac

bspc node -z "$dir" "$x" "$y" || bspc node -z "$falldir" "$x" "$y"
```
Le damos permisos de ejecución:
```
chmod +x /home/magnetist/.config/bspwm/scripts/bspwm_resize
```
Ahora si configuramos nuestro atajo que creamos 
```
nano ~/.config/sxhkd/sxhkdrc
```
==Nos vamos al final del archivo pegamos la ruta de nuestro script==
```/home/magnetist/.config/bspwm/scripts/bspwm_resize```==en el atajo que estamos configurando nos debe quedar como en la foto a continuación.==
![[Pasted image 20260524112414.png]]
```
super + alt + {Left,Down,Up,Right}
	/home/kali/.config/bspwm/scripts/bspwm_resize {west, south, north, east}
```

## Capitulo 2

- **Polybar**: Es una barra de tareas altamente personalizable para sistemas de ventanas X. Polybar se destaca por su flexibilidad y capacidad para mostrar información variada como la fecha, la utilización del CPU, la memoria, y mucho más. Puedes configurar completamente su apariencia y los módulos que muestra, lo que la hace muy popular entre los usuarios que desean un escritorio minimalista y funcional.

- **Picom**: Es un compositor para el sistema de ventanas X, lo que significa que maneja cómo se muestran las ventanas y los efectos visuales en el escritorio, como sombras, transparencias y animaciones suaves. Picom ayuda a mejorar la estética general del escritorio y reduce el desgarro de la pantalla durante la reproducción de video y el movimiento de ventanas.

- **Rofi**: Es un lanzador de aplicaciones ligero y personalizable, que también puede servir como conmutador de ventanas y más. Rofi permite a los usuarios buscar y lanzar aplicaciones rápidamente, cambiar entre ventanas activas, o incluso ejecutar comandos personalizados. Su interfaz es altamente configurable, lo que permite a los usuarios adaptarla a sus necesidades específicas y estética del escritorio.

**Instalación de la Polybar, Picom y Rofi**

**Instalación de la polybar**
```
sudo apt install polybar
```
**Instalación de picom**
```
sudo apt install libconfig-dev libdbus-1-dev libegl-dev libev-dev libgl-dev libepoxy-dev libpcre2-dev libpixman-1-dev libx11-xcb-dev libxcb1-dev libxcb-composite0-dev libxcb-damage0-dev libxcb-glx0-dev libxcb-image0-dev libxcb-present-dev libxcb-randr0-dev libxcb-render0-dev libxcb-render-util0-dev libxcb-shape0-dev libxcb-util-dev libxcb-xfixes0-dev meson ninja-build uthash-dev
```
**Nos vamos a la carpeta de descargas y nos clonamos el repositorio de picom**
```
cd /home/magnetist/Descargas && git clone https://github.com/yshui/picom.git
```
**Ahora para poder construir o instalar como sea.. ejecutamos**
```
cd /home/magnetist/Descargas/picom && meson setup --buildtype=release build && ninja -C build
```
**Ahora por último para realizar la instalación ejecutamos**
```
cd /home/magnetist/Descargas/picom && sudo ninja -C build install
```
**Ahora instalamos rofi ejecutamos lo siguiente**
```
sudo apt install rofi
```
**Ahora configuramos el atajo de teclado para rofi buscamos el atajo program launcher**
```
nano ~/.config/sxhkd/sxhkdrc
```
**debemos dejar nuestro atajo como en la captura a continuación**
![[Pasted image 20260524151236.png]]
**Para que el gestor de inicio de sesión (como GDM, LightDM, SDDM) detecte y muestre bspwm como opción en la pantalla de login donde eliges tu entorno de escritorio.
Los archivos `.desktop` en `/usr/share/xsessions/` son los que le dicen al sistema qué entornos de escritorio/gestores de ventanas están disponibles para iniciar sesión.**
```
sudo cp /home/magnetist/Descargas/bspwm/contrib/freedesktop/bspwm.desktop /usr/share/xsessions/
```
**Matamos la sesión actual para entrar con bspwm**
```
kill -9 -1
```


## Capitulo 3

- **Kitty:** Kitty es un emulador de terminal moderno para sistemas operativos basados en Unix, como Linux y macOS. Es especialmente conocido por su eficiencia y capacidad para manejar gráficos modernos como imágenes y emojis directamente en la terminal. Kitty es altamente personalizable y ofrece funcionalidades avanzadas como pestañas, división de ventanas, y transparencia, entre otros. Utiliza la aceleración por GPU para renderizar los textos, lo que lo hace particularmente rápido.

- **Hack Nerd Fonts:** Es una versión modificada de la fuente mono-espaciada Hack, que ha sido ampliada con una gran cantidad de iconos y símbolos adicionales, conocidos como "glyphs". Estos incluyen íconos de populares herramientas de desarrollo y sistemas, lo que hace a esta fuente muy útil para desarrolladores y usuarios de terminales, ya que permite visualizar íconos específicos de herramientas directamente en la interfaz de la terminal.

- **Feh:** Feh es un visor de imágenes ligero y rápido para Linux que también puede ser utilizado para configurar fondos de pantalla en sistemas de escritorio. Es muy eficiente y funciona bien en entornos de escritorio ligeros o configuraciones minimalistas, ya que no depende de grandes librerías gráficas. Feh puede ser utilizado en scripts y configuraciones para cambiar automáticamente fondos de pantalla o para mostrar imágenes en presentaciones de diapositivas.

**Configurando las fuentes, la Kitty e instalación de Feh**

**Instalamos las fuentes del sistema (hacknerdfonts) Descargamos Hack Nerd Font**
```
https://www.nerdfonts.com/font-downloads
```
![[Pasted image 20260524203537.png]]

**Para que el sistema pueda encontrar y usar la fuente la movemos al directorio correspondiente **
```
sudo mv /home/magnetist/Descargas/Hack.zip /usr/local/share/fonts && sudo unzip /usr/local/share/fonts/Hack.zip -d /usr/local/share/fonts
```

**Instalamos zsh que es la shell que vamos a estar utilizando donde instalaremos la power level 10k **
```
sudo apt install zsh
```

**Ahora para poder habilitar la clipboard de forma bidirecional debemos ejecutar lo siguiente para que nos cargue la instrucción a penas arranque el sistema**
```
nano ~/.config/bspwm/bspwmrc
```
**Agregamos la siguiente linea al final del archivo**
```
vmware-user &
```
**Debe quedar asi como en la foto**

![[Pasted image 20260524211339.png]]

**Ahora para actualizar la kitty a la ultima versión hacemos lo siguiente**
```
sudo apt remove kitty
```
**Ahora vamos al repo de kitty y descargamos la última versión**
```
https://github.com/kovidgoyal/kitty
```
![[Pasted image 20260524212637.png]]
**movemos el comprimido de kitty a /opt y lo descomprimimos (revisar la versión de kitty podria cambiar el nombre)**
```
sudo mkdir /opt/kitty && sudo mv /home/magnetist/Descargas/kitty-0.47.0-x86_64.txz /opt/kitty && sudo 7z x /opt/kitty/kitty-0.47.0-x86_64.txz -o/opt/kitty && sudo tar -xf /opt/kitty/kitty-0.47.0-x86_64.tar -C /opt/kitty
```
**Reconfiguramos el atajo de kitty (nueva ruta absoluta de kitty)**
```
nano ~/.config/sxhkd/sxhkdrc
```
**Configuramos el atajo como en la foto**
![[Pasted image 20260524214741.png]]
**Una vez guardado pulsamos windows + escape para que cargue la nueva configuración y consultamos la nueva versión de kitty con el siguiente comando**
```
kitty --version
```

**Se debe crear el siguiente archivo de configuracion del tema de kitty**
```
nano ~/.config/kitty/color.ini
```
**y añadimos el siguiente contenido al archivo color.ini
```
cursor_shape          Underline
cursor_underline_thickness 1
window_padding_width  20

# Special
foreground #a9b1d6
background #1a1b26

# Black
color0 #414868
color8 #414868

# Red
color1 #f7768e
color9 #f7768e

# Green
color2  #73daca
color10 #73daca

# Yellow
color3  #e0af68
color11 #e0af68

# Blue
color4  #7aa2f7
color12 #7aa2f7

# Magenta
color5  #bb9af7
color13 #bb9af7

# Cyan
color6  #7dcfff
color14 #7dcfff

# White
color7  #c0caf5
color15 #c0caf5

# Cursor
cursor #c0caf5
cursor_text_color #1a1b26

# Selection highlight
selection_foreground #7aa2f7
selection_background #28344a
```
**Se debe crear el siguiente archivo**
```
nano ~/.config/kitty/kitty.conf
```
**añadimos el siguiente contenido al archivo kitty.conf**
```
enable_audio_bell no

include color.ini

font_family HackNerdFont
font_size 13

disable_ligatures never

url_color #61afef

url_style curly

map ctrl+left neighboring_window left
map ctrl+right neighboring_window right
map ctrl+up neighboring_window up
map ctrl+down neighboring_window down

map f1 copy_to_buffer a
map f2 paste_from_buffer a
map f3 copy_to_buffer b
map f4 paste_from_buffer b

cursor_shape beam
cursor_beam_thickness 1.8

mouse_hide_wait 3.0
detect_urls yes

repaint_delay 10
input_delay 3
sync_to_monitor yes

map ctrl+shift+z toggle_layout stack
tab_bar_style powerline

inactive_tab_background #e06c75
active_tab_background #98c379
inactive_tab_foreground #000000
tab_bar_margin_color black

map ctrl+shift+enter new_window_with_cwd
map ctrl+shift+t new_tab_with_cwd

background_opacity 0.95

shell zsh
```

**Ahora configuramos el directorio .config de root**
```
sudo mkdir -p /root/.config/kitty && sudo cp /home/magnetist/.config/kitty/* /root/.config/kitty
```

**Ahora instalamos feh, que nos permitira cargar el fondo de pantalla cuando lo retoquemos en el bspwmrc al cargar el entorno nos va a cargar tambien el fondo de pantalla**
```
sudo apt install feh
```

**creamos el directorio para los wallpapers (Fondos)**
```
mkdir -p /home/magnetist/Escritorio/Fondos
```
==Ahora importante poner los fondos de pantalla en la carpeta creada recientemente /home/magnetist/Desktop/Fondos==

**Ahora para poner el fondo de pantalla que queremos ejecutamos el siguiente comando**
```
feh --bg-fill /home/magnetist/Escritorio/Fondos/imagen.jpg
```
**Pero para que siempre se cargue este fondo al cargar el entorno debemos configurar nuestro archivo bspwmrc**
```
nano ~/.config/bspwm/bspwmrc
```
**Cargamos la instrucción al final del archivo como en la foto**
![[Pasted image 20260525092800.png]]
==Si notas que ya no puedes copiar y pegar de forma bidireccional intenta poner la instrucción de vmware-user & en la última linea como en la imagen a continuación o apaga la maquina y reinicia vmware (cierra y vuelve abrir vmware).==
![[Pasted image 20260525100300.png]]

**Lo siguiente es opcional. Pasa que cuando lanzamos una kitty desde la kitty, podria mostrar advertencias como notificaciones, si nosotros no queremos esto debe instalar dunst como sistema de notificaciones**
```
sudo apt install dunst
```

**Cargamos la instrucción en el bspwmrc como en la imagen**
```
nano ~/.config/bspwm/bspwmrc
```
![[Pasted image 20260525100922.png]]

**Atajos de teclado kitty
splitear terminal kitty = ctrl + shift + enter 
reparte de forma equitativa = ctrl + shift + l
cerrar división = ctrl + shift + w
resizear = ctrl + shift + r
abrir nuevo espacio de trabajo = ctrl + shift + t
renombrar espacio de trabajo = ctrl + shift + alt +t
hacer zoom = ctrl + shift + z
**
**kitty permite ver imagenes por la terminal ImageMagick es una herramienta para manipular imágenes desde la terminal**.
```
sudo apt install imagemagick
```
**Ahora para abrir una imagen por terminal con kitty usamos el siguiente comando**
```
kitty +kitten icat imagen.jpg
```

## Capitulo 4

**Polybar** es una herramienta muy utilizada en la personalización de entornos de escritorio en sistemas Linux, especialmente en aquellos que emplean gestores de ventanas livianos o "tiling window managers" como **i3**, **bspwm**, y otros. Es una barra de estado que se destaca por ser altamente configurable y modular.

Polybar permite a los usuarios crear barras de estado que se adaptan precisamente a sus necesidades y estética del escritorio. Puedes configurar elementos como módulos de reloj, indicadores de batería, controles de volumen, monitores de sistema (como CPU, memoria, etc.), espacios de trabajo y muchos otros. Cada módulo en la barra puede ser personalizado en términos de funcionalidad y apariencia.

La configuración de Polybar se realiza a través de archivos de texto plano, lo que proporciona una gran flexibilidad. Los usuarios pueden escribir sus propios módulos usando scripts en diferentes lenguajes de programación o adaptar módulos existentes para personalizar su experiencia. Además, Polybar es capaz de lanzar y mostrar notificaciones o resultados de comandos específicos, lo que lo hace una herramienta extremadamente potente para aquellos que desean tener un control total sobre la información que se muestra en su entorno de escritorio.

**Despliegue de la Polybar**

**Primero nos vamos a clonar el siguiente repositorio Es un dotfiles repo, o sea una colección de archivos de configuración ya personalizados para montar un entorno de escritorio Linux estético con temática azul de forma rápida, sin tener que configurar todo desde cero.**

**Entonces nos vamos a nuestra carpeta de descargas y nos clonamos el siguiente repositorio**
```
git clone https://github.com/VaughnValle/blue-sky.git
```
**Creamos nuestro directorio polybar**
```
mkdir /home/magnetist/.config/polybar
```
**Copiamos los archivos del directorio polybar en el repo recientemente clonado (blue-sky).**
```
cp -r /home/magnetist/Descargas/blue-sky/polybar/* ~/.config/polybar 
```
**Ahora para cargar la polybar agregamos la instrucción al bspwmrc de la siguiente forma como aparece en la imagen. 
```
~/.config/polybar/./launch.sh &
```
![[Pasted image 20260525132715.png]]

**Agregamos la fuente de la polybar**
```
sudo cp -r /home/magnetist/Descargas/blue-sky/polybar/fonts /usr/share/fonts/truetype
```

**Para que esto de las fuentes surja efecto a futuro debemos ejecutar Actualiza la caché de fuentes del sistema para que reconozca las fuentes nuevas que hayas instalado.**
```
fc-cache -v
```


## Capitulo 5

**Picom** es un compositor para sistemas de ventanas X, utilizado comúnmente en entornos de escritorio Linux. Es un derivado de Compton, que a su vez se basó en xcompmgr-dana, y es ampliamente usado en configuraciones con gestores de ventanas que no incluyen su propio sistema de composición, especialmente en entornos minimalistas como i3, bspwm, y otros.

Picom se encarga de añadir efectos visuales que no solo mejoran la estética del escritorio, sino que también pueden ayudar a hacer la interfaz más amigable y menos cansada para la vista.

Entre las funcionalidades que ofrece Picom se encuentran:

- **Sombras**: Añade sombras a las ventanas, lo que ayuda a mejorar la percepción de profundidad en el escritorio. Las sombras pueden ser configuradas en términos de color, tamaño, desenfoque, y opacidad.
    
- **Bordeados y esquinas redondeadas**: Permite redondear las esquinas de las ventanas, lo que suaviza la apariencia general del entorno de escritorio. También puede gestionar los bordes de las ventanas.
    
- **Transparencias y difuminados**: Picom puede gestionar la transparencia de las ventanas, los menús y la terminal, permitiendo configurar diferentes niveles de transparencia y efectos de desenfoque. Estos efectos de desenfoque se pueden aplicar a áreas detrás de ventanas transparentes para mejorar la legibilidad y la estética.
    
- **Animaciones**: Aunque más limitado en comparación con otros compositores como Compiz, Picom también puede manejar algunas animaciones básicas para minimizar y restaurar ventanas.
    
- **Prevención de tearing**: Picom ayuda a eliminar o reducir el "tearing" de la pantalla, un problema común donde la imagen no se sincroniza correctamente durante el refresco de la pantalla, lo que resulta en una línea horizontal o varias que descomponen la imagen correctamente renderizada.
    

La configuración de Picom se realiza a través de un archivo de configuración, donde los usuarios pueden detallar sus preferencias para cada uno de estos efectos. Esto lo hace altamente personalizable y muy popular entre los usuarios que buscan mejorar tanto el rendimiento como la apariencia de sus escritorios.

Recordad que este archivo es totalmente personalizable y debéis ajustarlo en base a las capacidades de vuestro equipo o máquina virtual, para evitar que os genere impacto en el rendimiento.

**Configurando los bordeados, las sombras y los difuminados con Picom**

**Primero creamos nuestro directorio de picom y el archivo de configuración de picom**
```
mkdir ~/.config/picom && nano ~/.config/picom/picom.conf
```
**Dentro de nuestro archivo picom.conf pegamos todo el siguiente archivo.**

```
##############################################################################
#                                  CORNERS                                   #
##############################################################################
# requires: https://github.com/sdhand/compton
corner-radius = 20;
rounded-corners-exclude = [
  #"window_type = 'normal'",
  #"class_g = 'firefox'",
];

round-borders = 20;
round-borders-exclude = [
  #"class_g = 'TelegramDesktop'",
];

# Specify a list of border width rules, in the format `PIXELS:PATTERN`, 
# Note we don't make any guarantee about possible conflicts with the
# border_width set by the window manager.
#
# example:
#    round-borders-rule = [ "2:class_g = 'URxvt'" ];
#
round-borders-rule = [];

##############################################################################
#                                  SHADOWS                                   #
##############################################################################

# Enabled client-side shadows on windows. Note desktop windows 
# (windows with '_NET_WM_WINDOW_TYPE_DESKTOP') never get shadow, 
# unless explicitly requested using the wintypes option.
#
shadow = true

# The blur radius for shadows, in pixels. (defaults to 12)
shadow-radius = 15

# The opacity of shadows. (0.0 - 1.0, defaults to 0.75)
shadow-opacity = .5

# The left offset for shadows, in pixels. (defaults to -15)
shadow-offset-x = -15

# The top offset for shadows, in pixels. (defaults to -15)
shadow-offset-y = -15

# Avoid drawing shadows on dock/panel windows. This option is deprecated,
# you should use the *wintypes* option in your config file instead.
#
# no-dock-shadow = false

# Don't draw shadows on drag-and-drop windows. This option is deprecated, 
# you should use the *wintypes* option in your config file instead.
#
# no-dnd-shadow = false

# Red color value of shadow (0.0 - 1.0, defaults to 0).
# shadow-red = .18

# Green color value of shadow (0.0 - 1.0, defaults to 0).
# shadow-green = .19

# Blue color value of shadow (0.0 - 1.0, defaults to 0).
# shadow-blue = .20

# Do not paint shadows on shaped windows. Note shaped windows 
# here means windows setting its shape through X Shape extension. 
# Those using ARGB background is beyond our control. 
# Deprecated, use 
#   shadow-exclude = 'bounding_shaped'
# or 
#   shadow-exclude = 'bounding_shaped && !rounded_corners'
# instead.
#
# shadow-ignore-shaped = ''

# Specify a list of conditions of windows that should have no shadow.
#
# examples:
#   shadow-exclude = "n:e:Notification";
#
# shadow-exclude = []
shadow-exclude = [
    "class_g = 'firefox' && argb"
];

# Specify a X geometry that describes the region in which shadow should not
# be painted in, such as a dock window region. Use 
#    shadow-exclude-reg = "x10+0+0"
# for example, if the 10 pixels on the bottom of the screen should not have shadows painted on.
#
# shadow-exclude-reg = "" 

# Crop shadow of a window fully on a particular Xinerama screen to the screen.
# xinerama-shadow-crop = false

##############################################################################
#                                  FADING                                    #
##############################################################################

# Fade windows in/out when opening/closing and when opacity changes,
#  unless no-fading-openclose is used.
#fading = true

# Opacity change between steps while fading in. (0.01 - 1.0, defaults to 0.028)
# fade-in-step = 0.028
fade-in-step = 0.01;

# Opacity change between steps while fading out. (0.01 - 1.0, defaults to 0.03)
# fade-out-step = 0.03
fade-out-step = 0.01;

# The time between steps in fade step, in milliseconds. (> 0, defaults to 10)
# fade-delta = 10

# Specify a list of conditions of windows that should not be faded.
# fade-exclude = []

# Do not fade on window open/close.
# no-fading-openclose = false

# Do not fade destroyed ARGB windows with WM frame. Workaround of bugs in Openbox, Fluxbox, etc.
# no-fading-destroyed-argb = false

##############################################################################
#                                   OPACITY                                  #
##############################################################################

# Opacity of inactive windows. (0.1 - 1.0, defaults to 1.0)
inactive-opacity = 1.0

# Opacity of window titlebars and borders. (0.1 - 1.0, disabled by default)
frame-opacity = 1.0

# Default opacity for dropdown menus and popup menus. (0.0 - 1.0, defaults to 1.0)
opacity = 1.0

# Let inactive opacity set by -i override the '_NET_WM_OPACITY' values of windows.
# inactive-opacity-override = true
inactive-opacity-override = false;

# Default opacity for active windows. (0.0 - 1.0, defaults to 1.0)
active-opacity = 1.0

# Dim inactive windows. (0.0 - 1.0, defaults to 0.0)
# inactive-dim = 0.0

# Specify a list of conditions of windows that should always be considered focused.
# focus-exclude = []
focus-exclude = [ "class_g = 'Cairo-clock'" ];

# Use fixed inactive dim value, instead of adjusting according to window opacity.
# inactive-dim-fixed = 1.0

# Specify a list of opacity rules, in the format `PERCENT:PATTERN`, 
# like `50:name *= "Firefox"`. picom-trans is recommended over this. 
# Note we don't make any guarantee about possible conflicts with other 
# programs that set '_NET_WM_WINDOW_OPACITY' on frame or client windows.
# example:
#    opacity-rule = [ "80:class_g = 'URxvt'" ];
#
# opacity-rule = []

# opacity-rule = [ "98:class_g = 'Polybar'" ]

##############################################################################
#                                    BLUR                                    #
##############################################################################

# Parameters for background blurring, see the *BLUR* section for more information.
blur-method = "dual_kawase"
blur-size = 2
blur-strength = 3

# Blur background of semi-transparent / ARGB windows. 
# Bad in performance, with driver-dependent behavior. 
# The name of the switch may change without prior notifications.
#
blur-background = true

# Blur background of windows when the window frame is not opaque. 
# Implies:
#    blur-background 
# Bad in performance, with driver-dependent behavior. The name may change.
#
#blur-background-frame = false


# Use fixed blur strength rather than adjusting according to window opacity.
#blur-background-fixed = false


# Specify the blur convolution kernel, with the following format:
# example:
#   blur-kern = "5,5,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1";
#
# blur-kern = ''
# blur-kern = "3x3box";

# Exclude conditions for background blur.
# blur-background-exclude = []
#blur-background-exclude = [
#    "! name~=''",
#    "name *= 'slop'",
#    "window_type = 'dock'",
#    "window_type = 'desktop'",
#    "_GTK_FRAME_EXTENTS@:c"
#];

##############################################################################
#                                    GENERAL                                 #
##############################################################################

# Daemonize process. Fork to background after initialization. Causes issues with certain (badly-written) drivers.
# daemon = false

# Specify the backend to use: `xrender`, `glx`, or `xr_glx_hybrid`.
# `xrender` is the default one.
#
# backend = 'glx'
backend = "glx";

# Enable/disable VSync.
# vsync = false
vsync = false

# Enable remote control via D-Bus. See the *D-BUS API* section below for more details.
# dbus = false

# Try to detect WM windows (a non-override-redirect window with no 
# child that has 'WM_STATE') and mark them as active.
#
# mark-wmwin-focused = false
mark-wmwin-focused = true;

# Mark override-redirect windows that doesn't have a child window with 'WM_STATE' focused.
# mark-ovredir-focused = false
mark-ovredir-focused = true;

# Try to detect windows with rounded corners and don't consider them 
# shaped windows. The accuracy is not very high, unfortunately.
#
# detect-rounded-corners = false
detect-rounded-corners = true;

# Detect '_NET_WM_OPACITY' on client windows, useful for window managers
# not passing '_NET_WM_OPACITY' of client windows to frame windows.
#
# detect-client-opacity = false
detect-client-opacity = true;

# Specify refresh rate of the screen. If not specified or 0, picom will 
# try detecting this with X RandR extension.
#
# refresh-rate = 60
# refresh-rate = 0

# Limit picom to repaint at most once every 1 / 'refresh_rate' second to 
# boost performance. This should not be used with 
#   vsync drm/opengl/opengl-oml
# as they essentially does sw-opti's job already, 
# unless you wish to specify a lower refresh rate than the actual value.
#
# sw-opti = 

# Use EWMH '_NET_ACTIVE_WINDOW' to determine currently focused window, 
# rather than listening to 'FocusIn'/'FocusOut' event. Might have more accuracy, 
# provided that the WM supports it.
#
# use-ewmh-active-win = false

# Unredirect all windows if a full-screen opaque window is detected, 
# to maximize performance for full-screen windows. Known to cause flickering 
# when redirecting/unredirecting windows.
#
# unredir-if-possible = false

# Delay before unredirecting the window, in milliseconds. Defaults to 0.
# unredir-if-possible-delay = 0

# Conditions of windows that shouldn't be considered full-screen for unredirecting screen.
# unredir-if-possible-exclude = []

# Use 'WM_TRANSIENT_FOR' to group windows, and consider windows 
# in the same group focused at the same time.
#
# detect-transient = false
detect-transient = true

# Use 'WM_CLIENT_LEADER' to group windows, and consider windows in the same 
# group focused at the same time. 'WM_TRANSIENT_FOR' has higher priority if 
# detect-transient is enabled, too.
#
# detect-client-leader = false
detect-client-leader = true

# Resize damaged region by a specific number of pixels. 
# A positive value enlarges it while a negative one shrinks it. 
# If the value is positive, those additional pixels will not be actually painted 
# to screen, only used in blur calculation, and such. (Due to technical limitations, 
# with use-damage, those pixels will still be incorrectly painted to screen.) 
# Primarily used to fix the line corruption issues of blur, 
# in which case you should use the blur radius value here 
# (e.g. with a 3x3 kernel, you should use `--resize-damage 1`, 
# with a 5x5 one you use `--resize-damage 2`, and so on). 
# May or may not work with *--glx-no-stencil*. Shrinking doesn't function correctly.
#
# resize-damage = 1

# Specify a list of conditions of windows that should be painted with inverted color. 
# Resource-hogging, and is not well tested.
#
# invert-color-include = []

# GLX backend: Avoid using stencil buffer, useful if you don't have a stencil buffer. 
# Might cause incorrect opacity when rendering transparent content (but never 
# practically happened) and may not work with blur-background. 
# My tests show a 15% performance boost. Recommended.
#
# glx-no-stencil = false

# GLX backend: Avoid rebinding pixmap on window damage. 
# Probably could improve performance on rapid window content changes, 
# but is known to break things on some drivers (LLVMpipe, xf86-video-intel, etc.).
# Recommended if it works.
#
# glx-no-rebind-pixmap = false

# Disable the use of damage information. 
# This cause the whole screen to be redrawn everytime, instead of the part of the screen
# has actually changed. Potentially degrades the performance, but might fix some artifacts.
# The opposing option is use-damage
#
# no-use-damage = false
use-damage = false

# Use X Sync fence to sync clients' draw calls, to make sure all draw 
# calls are finished before picom starts drawing. Needed on nvidia-drivers 
# with GLX backend for some users.
#
# xrender-sync-fence = false

# GLX backend: Use specified GLSL fragment shader for rendering window contents. 
# See `compton-default-fshader-win.glsl` and `compton-fake-transparency-fshader-win.glsl` 
# in the source tree for examples.
#
# glx-fshader-win = ''

# Force all windows to be painted with blending. Useful if you 
# have a glx-fshader-win that could turn opaque pixels transparent.
#
# force-win-blend = false

# Do not use EWMH to detect fullscreen windows. 
# Reverts to checking if a window is fullscreen based only on its size and coordinates.
#
# no-ewmh-fullscreen = false

# Dimming bright windows so their brightness doesn't exceed this set value. 
# Brightness of a window is estimated by averaging all pixels in the window, 
# so this could comes with a performance hit. 
# Setting this to 1.0 disables this behaviour. Requires --use-damage to be disabled. (default: 1.0)
#
# max-brightness = 1.0

# Make transparent windows clip other windows like non-transparent windows do,
# instead of blending on top of them.
#
# transparent-clipping = false

# Set the log level. Possible values are:
#  "trace", "debug", "info", "warn", "error"
# in increasing level of importance. Case doesn't matter. 
# If using the "TRACE" log level, it's better to log into a file 
# using *--log-file*, since it can generate a huge stream of logs.
#
# log-level = "debug"
log-level = "warn";

# Set the log file.
# If *--log-file* is never specified, logs will be written to stderr. 
# Otherwise, logs will to written to the given file, though some of the early 
# logs might still be written to the stderr. 
# When setting this option from the config file, it is recommended to use an absolute path.
#
# log-file = '/path/to/your/log/file'

# Show all X errors (for debugging)
# show-all-xerrors = false

# Write process ID to a file.
# write-pid-path = '/path/to/your/log/file'

# Window type settings
# 
# 'WINDOW_TYPE' is one of the 15 window types defined in EWMH standard: 
#     "unknown", "desktop", "dock", "toolbar", "menu", "utility", 
#     "splash", "dialog", "normal", "dropdown_menu", "popup_menu", 
#     "tooltip", "notification", "combo", and "dnd".
# 
# Following per window-type options are available: ::
# 
#   fade, shadow:::
#     Controls window-type-specific shadow and fade settings.
# 
#   opacity:::
#     Controls default opacity of the window type.
# 
#   focus:::
#     Controls whether the window of this type is to be always considered focused. 
#     (By default, all window types except "normal" and "dialog" has this on.)
# 
#   full-shadow:::
#     Controls whether shadow is drawn under the parts of the window that you 
#     normally won't be able to see. Useful when the window has parts of it 
#     transparent, and you want shadows in those areas.
# 
#   redir-ignore:::
#     Controls whether this type of windows should cause screen to become 
#     redirected again after been unredirected. If you have unredir-if-possible
#     set, and doesn't want certain window to cause unnecessary screen redirection, 
#     you can set this to `true`.
#
wintypes:
{
  tooltip = { fade = true; shadow = true; shadow-radius = 0; shadow-opacity = 1.0; shadow-offset-x = -20; shadow-offset-y = -20; opacity = 0.8; full-shadow = true; }; 
  dnd = { shadow = false; }
  dropdown_menu = { shadow = false; };
  popup_menu    = { shadow = false; };
  utility       = { shadow = false; };
}
``` 

**Ahora debemos cargar una instrucción en bspwmrc que levante nuestra configuración de picom**
```
nano ~/.config/bspwm/bspwmrc
```
**Agregamos la siguiente instrucción al final del archivo**
 ```
 picom &
 ```
![[Pasted image 20260525183106.png]]

**Ahora configuramos nuestro archivo picom.conf en caso de querer cambiar algo**
```
nano ~/.config/picom/picom.conf
```


## Capitulo 6

**ZSH (Z Shell)**

ZSH, o Z Shell, es un intérprete de comandos para sistemas Unix, que se utiliza como una alternativa avanzada al tradicional shell Bash. Ofrece muchas mejoras en términos de características, plugins, y temas, lo que lo hace muy popular entre los usuarios avanzados y desarrolladores.

Algunas de las características más notables de ZSH incluyen:

- **Autocompletado**: ZSH proporciona un sistema de autocompletado potente y versátil que puede predecir comandos basados en el contexto, incluyendo opciones y parámetros.
    
- **Corrección de errores**: Ofrece sugerencias de corrección cuando se escribe un comando erróneamente.
    
- **Gestión de scripts**: ZSH es compatible con todos los scripts de Bourne Shell y Bash, y añade sus propias mejoras en la programación de scripts.
    
- **Personalización**: Se puede personalizar profundamente mediante temas y configuraciones que pueden cambiar su apariencia y comportamiento.
    

**Powerlevel10k**

Powerlevel10k es un tema para ZSH diseñado para ser visualmente atractivo y altamente informativo. Está diseñado para ser una versión más rápida y personalizable del popular tema Powerlevel9k.

Algunas de las características que lo hacen destacar incluyen:

- **Velocidad**: Es significativamente más rápido que otros temas para ZSH, lo que reduce el tiempo de inicio del terminal y la latencia al escribir comandos.
    
- **Personalizable**: Viene con un asistente de configuración que guía a los usuarios a través del proceso de configuración, permitiendo personalizar el prompt dependiendo de las preferencias del usuario.
    
- **Información contextual**: Muestra información útil en el prompt según el contexto, como el estado del repositorio git, el usuario actual, el tiempo de ejecución de comandos, y mucho más.
    
- **Iconos y fuentes**: Utiliza fuentes de Nerd Fonts para mostrar iconos y otros elementos gráficos que hacen que la información sea fácil de leer y visualmente atractiva.
    

Juntos, ZSH y Powerlevel10k ofrecen una experiencia de terminal rica y eficiente, mejorando tanto la funcionalidad como la apariencia del entorno de línea de comandos. Estas herramientas son particularmente populares entre los desarrolladores y los entusiastas de la personalización de sistemas Unix/Linux.

**Configurando la ZSH e instalando Powerlevel10k**

**Descargamos plugins de zsh que mejoran la experiencia en la terminal luego si queremos cargar estos plugins debemos cargarlos en la zshrc**
 ```
 sudo apt install zsh-autosuggestions zsh-syntax-highlighting
 ``` 
**Instalamos la powerlevel10k**
**lo hacemos como usuario normal no privilegiado en el directorio del usuario no priv /home/magnetist**
```
git clone --depth=1 https://github.com/romkatv/powerlevel10k.git ~/powerlevel10k
echo 'source ~/powerlevel10k/powerlevel10k.zsh-theme' >>~/.zshrc
```
**Despues ejecutamos el siguiente comando**
```
zsh
```
**se vera algo asi, hay que ir respondiendo las preguntas**
![[Pasted image 20260526184600.png]]
**Luego de responder todas las preguntas estaría instalado para el usuario no privilegiado**
**Ahora abrimos el archivo zshrc y en donde se está cargando el tema de la powerlevel10k indicamos de la siguiente forma la ruta absoluta ya que la zshrc del usuario root va a ser un enlace simbolico a la zshrc del usuario no privilegiado**
![[Pasted image 20260526185926.png]]

**Ahora quitamos algunas cosas que no queremos en la powerlevel10k**
**Por ejemplo ahora mismo nuestra terminal se ve asi**
![[Pasted image 20260526191410.png]]
**y queremos quitar lo que aparece en la derecha porque estorba**
![[Pasted image 20260526191502.png]]
**Procedemos hacer lo siguiente**
```
nano ~/.p10k.zsh
```
**Buscamos POWERLEVEL9K_RIGHT_PROPT_ELEMENTS y comentamos todo como en la foto**
![[Pasted image 20260526191113.png]]
![[Pasted image 20260526191245.png]]

**Ahora estando dentro del mismo archivo .p10k.zsh buscamos la linea # The list of segments shown on the left. Fill it with the most important segments. y agregamos lo siguiente**

```
context
command_execution_time
status
```
**Lo dejamos como en la foto**
![[Pasted image 20260526205302.png]]

**Ahora lo hacemos para el usuario root**
```
sudo su
```
**Hacemos el comando cd para entrar en el directorio de root**
```
cd
```
**Instalamos powerlevel10k para root**
```
git clone --depth=1 https://github.com/romkatv/powerlevel10k.git ~/powerlevel10k
echo 'source ~/powerlevel10k/powerlevel10k.zsh-theme' >>~/.zshrc
```
**hacemos lo mismo que hicimos con el usuario no privilegiado ejecutamos**
```
zsh
```

**Luego de haber instalado powerlevel10k para root ahora configuramos la powerlevel10k de root**
```
nano ~/.p10k.zsh
```
**Buscamos la linea # The list of segments shown on the left. Fill it with the most important segments. y agregamos lo siguiente**
```
context
command_execution_time
status
```
![[Pasted image 20260526211349.png]]

**Ahora comentamos los del lado derecho igual que como con el usuario no privilegiado en la siguiente captura solo se muestran alguna de las lineas comentadas pero se debe comentar todas igual que lo hicimos en la anterior con el usuario no privilegiado**
![[Pasted image 20260526211445.png]]

**Ahora vamos a crear el enlace simbolico de la zshrc del usuario estandar para zshrc de root ejecutamos el siguiente comando estando como root**

 ```
 sudo ln -s -f /home/magnetist/.zshrc /root/.zshrc
 ``` 
**Volvemos al usuario sin privilegios y vamos a configurar el historial de comandos desde la zshrc**

```
nano ~/.zshrc
```
**Agregamos lo siguiente al final del archivo**
```
# History
HISTFILE=~/.zsh_history
HISTSIZE=10000
SAVEHIST=10000 
setopt histignorealldups sharehistory
```
**se debería ver asi**
![[Pasted image 20260526223423.png]]

**Agregamos la configuración del autocompletado de zsh en zshrc agregamos lo siguiente al final del archivo**
```
# Use modern completion system
autoload -Uz compinit 
compinit
 
zstyle ':completion:*' auto-description 'specify: %d'
zstyle ':completion:*' completer _expand _complete _correct _approximate
zstyle ':completion:*' format 'Completing %d' 
zstyle ':completion:*' group-name ''
zstyle ':completion:*' menu select=2
eval "$(dircolors -b)"
zstyle ':completion:*:default' list-colors ${(s.:.)LS_COLORS}
zstyle ':completion:*' list-colors ''
zstyle ':completion:*' list-prompt %SAt %p: Hit TAB for more, or the character to insert%s
zstyle ':completion:*' matcher-list '' 'm:{a-z}={A-Z}' 'm:{a-zA-Z}={A-Za-z}' 'r:|[._-]=* r:|=* l:|=*'
zstyle ':completion:*' menu select=long   
zstyle ':completion:*' select-prompt %SScrolling active: current selection at %p%s
zstyle ':completion:*' use-compctl false
zstyle ':completion:*' verbose true
 
zstyle ':completion:*:*:kill:*:processes' list-colors '=(#b) #([0-9]#)*=0=01;31'
zstyle ':completion:*:kill:*' command 'ps -u $USER -o pid,%cpu,tty,cputime,cmd'
```
**Instalamos el siguiente plugin que nos sirve para ejecutar el último comando ejecutado pero con sudo nos ponemos como root y ejecutamos el siguiente comando**
```
mkdir /usr/share/zsh-sudo && cd /usr/share/zsh-sudo && wget https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/refs/heads/master/plugins/sudo/sudo.plugin.zsh
```

**Ahora estando como usuario sin privilegios incorporamos nuestro plugin nuevo al zshrc**
```
nano ~/.zshrc
```
**Pegamos lo siguiente al final del archivo zshrc**
```
# ZSH Sudo

if [ -f /usr/share/zsh-sudo/sudo.plugin.zsh ]; then
    source /usr/share/zsh-sudo/sudo.plugin.zsh
fi
```
**Nos deberia quedar como en la imagen a continuación**
![[Pasted image 20260526231003.png]]
**recargamos**
```
source ~/.zshrc
```
**Ahora si presionamos esc dos veces ejecutaremos el comando anterior con sudo**

## Capitulo 7

**Batcat**

Batcat es la versión distribuida en Debian y Ubuntu del programa **bat**, una herramienta de línea de comandos que sirve como una versión mejorada del clásico comando **cat** de Unix. Batcat ofrece resaltado de sintaxis para una gran variedad de lenguajes de programación y formatos de archivo, facilitando la lectura y comprensión del código directamente en la terminal. Además, integra funcionalidades como la integración con git para mostrar diferencias en el código, numeración de líneas, y la capacidad de previsualizar el contenido de archivos en formato paginado.

Esta herramienta es especialmente útil para desarrolladores y personas que trabajan frecuentemente con código fuente o scripts, ya que mejora significativamente la legibilidad y la eficiencia al explorar o revisar archivos en la terminal.

**Lsd**

Lsd (abreviatura de LSDeluxe) es un reemplazo moderno para el tradicional comando **ls** de Unix, diseñado para mejorar la visualización de los archivos en la terminal. Lsd ofrece un resaltado de colores basado en el tipo de archivo y permisos, además de utilizar iconos para cada tipo de archivo, lo que hace que la navegación y comprensión de la estructura de directorios sea mucho más intuitiva y visualmente agradable. Al igual que bat, lsd soporta fuentes de Nerd Fonts para mostrar iconos, y puede ser completamente personalizado mediante un archivo de configuración para adaptarse a las preferencias del usuario.

Lsd también soporta características como el árbol de directorios directamente en la lista de archivos, lo cual es útil para obtener una visión rápida de la jerarquía de directorios sin necesidad de comandos adicionales. Su funcionalidad y estética mejorada lo hacen popular entre los usuarios que desean una experiencia más rica y eficiente en la línea de comandos.

**Vamos a instalar batcat**
```
https://github.com/sharkdp/bat
```
**Nos vamos a los releases**
![[Pasted image 20260527120840.png]]

**Descargamos este**
![[Pasted image 20260527120724.png]]

**Nos vamos a la carpeta donde lo descargamos**
```
cd /home/magnetist/Descargas
```
**Instalamos**
```
sudo dpkg -i bat_0.26.1_amd64.deb
```

**Ahora instalamos lsd nos dirigimos a**
```
https://github.com/lsd-rs/lsd
```
**Nos vamos releases**
![[Pasted image 20260527121331.png]]
**Descargamos este que aparece en la imagen**
![[Pasted image 20260527121422.png]]
**Nos vamos al directorio donde lo descargamos**
```
cd /home/magnetist/Descargas
```
**Instalamos lsd**
```
sudo dpkg -i lsd_1.2.0_amd64.deb
```

**Ahora para hacer que cuando hagamos ls aplique un lsd y cuando hagamos cat aplique un batcat debemos pegar los siguientes alias en la zshrc de nuestro usuario sin privilegios obvio**

```
# Custom Aliases
    
# -----------------------------------------------
    
# bat
    
alias cat='bat'
    
alias catn='bat --style=plain'
    
alias catnp='bat --style=plain --paging=never'
    

# ls
    
alias ll='lsd -lh --group-dirs=first'
    
alias la='lsd -a --group-dirs=first'
    
alias l='lsd --group-dirs=first'
    
alias lla='lsd -lha --group-dirs=first'
    
alias ls='lsd --group-dirs=first'
```
**Nos debe quedar algo asi**
![[Pasted image 20260527122152.png]]


**Configuración del path por ahora opcional**

```
nano ~/.zshrc
```

**Agregamos el path que queremos cargar al iniciar nuestro entorno lo ponemos al final del archivo .zshrc**

```
# PATH
export PATH="/opt/kitty/bin:/home/magnetist/.local/bin:/usr/local/sbin:/usr/sbin:/sbin:/usr/local/bin:/usr/bin:/bin:/usr/local/games:/usr/games:/home/magnetist/.dotnet/tools"
```

## Capitulo 8

**Antes que todo configuraremos el boton de apgado cuando elegimos la opción de logout no esta cerrando sesión así que tenemos que definir correctamente la instrucción ejecutamos lo siguiente**
```
nano ~/.config/polybar/scripts/powermenu
```
**Nos dirigimos a $logout) y indicamos la correcta instrucción para matar la sesión**
```
kill -TERM -1
```
**Tiene que quedar como aparece en la siguiente imagen**
![[Pasted image 20260528003050.png]]
**Ahora hacemos lo mismo con ~/.config/polybar/scripts/powermenu_alt**
```
nano ~/.config/polybar/scripts/powermenu_alt
```
**Nos dirigimos a $logout) y indicamos la correcta instrucción para matar la sesión**
```
kill -TERM -1
```
**Tiene que quedar como aparece en la siguiente imagen**
![[Pasted image 20260528003348.png]]

**Configurando y creando nuevos módulos en la Polybar**

```
nano ~/.config/polybar/launch.sh
```

**Comentamos la siguiente línea que sería básicamente para quitar el sonido de la polybar ya que es innecesario lo dejamos como en la foto**
![[Pasted image 20260527211952.png]]

**Del lado izquierdo tambien comentamos la siguiente línea ya que no nos interesa la fecha en la polybar**
![[Pasted image 20260527212314.png]]

**Cambiamos el icono del bar/log**
```
nano ~/.config/polybar/current.ini
```
**filtramos en el archivo la siguiente cadena**
 ```
module/my-text-label
 ```
 **Nos vamos a la siguiente página de hack nerd fonts para elegir un icono**
 ```
 https://www.nerdfonts.com/cheat-sheet
 ```
 **Luego de haber copiado el icono lo pegamos de la siguiente forma como indica la imagen**
 ![[Pasted image 20260527214010.png]]
 **Ahora para que aparezca nuestro icono debemos agregar la fuente de hack nerd fonts en nuestro archivo filtramos la siguiente cadena dentro del archivo**
  ```
font-6
  ```
  
  **Ahora agregamos nuestra fuente añadimos la siguiente línea como indica la foto**
  ```
font-7 = "Hack Nerd Font Mono:size=30;6"
  ```
![[Pasted image 20260527214522.png]]
**Guardamos y recargamos bspwm deberíamos ver nuestro icono que añadimos como se muestra en la siguiente imagen**
![[Pasted image 20260527214641.png]]

**Ahora agregamos una barra porpia que nos mostrara nuestra dirección ip privada**
```
nano ~/.config/polybar/launch.sh
```
**En las barras del lado izquierdo añadimos la siguiente línea como aparece en la imagen**
```
polybar ethernet_bar -c ~/.config/polybar/current.ini &
```
![[Pasted image 20260527215651.png]]

**Ahora configuramos nuestra barra**
```
nano ~/.config/polybar/current.ini
```
**Dentro del archivo filtramos por la cadena bar/secondary y hacemos espacio para pegar nuestra barra**
```
[bar/ethernet_bar]
inherit = bar/main
width = 12%
height = 30
offset-x = 3.8%
offset-y = 15
#background = ${color.bg}
background = #aa1a1b26
foreground = ${color.white}
bottom = false
padding = 1
;padding-top = 2
module-margin-left = 0
module-margin-right = 0
;modules-left = date sep mpd
modules-center = ethernet_status
wm-restack = bspwm
```

**Nos debería quedar como en la imagen**
![[Pasted image 20260527230022.png]]

**Debemos definir el modulo de nuestra barra vamos hasta el final del archivo current.init y pegamos lo siguiente**
```
[module/ethernet_status]
type = custom/script
interval = 2
exec = ~/.config/scripts/ethernet_status.sh 
```
**Debe quedar como en la imagen a continuación**
![[Pasted image 20260527233030.png]]
**Creamos el directorio scripts**
```
mkdir ~/.config/scripts
```

**Creamos el scripts de ethernet_status**
```
nano ~/.config/scripts/ethernet_status.sh
```
**Le damos el siguiente contenido a nuestro script**
```
#!/bin/bash
echo "%{F#2495e7}󰈀 %{F#ffffff}$(/usr/sbin/ifconfig eth0 | grep "inet " | awk '{print $2}')%{u-}"
```
**Le damos permisos de ejecución**
```
chmod +x ~/.config/scripts/ethernet_status.sh
```

**Incorporamos otra barra que va a cargar otro modulo para mostrar la ip de nuestra vpn**

```
nano ~/.config/polybar/launch.sh
```
**Agregamos la siguiente linea en las barras de la izquierda**
```
polybar vpn_bar -c ~/.config/polybar/current.ini &
```
**Nos debería quedar como en la imagen**
![[Pasted image 20260527231359.png]]

**Ahora salimos y tenemos que crear vpn_bar**
```
nano ~/.config/polybar/current.ini
```

**Dentro del archivo current.ini filtramos por bar/ethernet hacemos un espacio por encima de bar/ethernet y pegamos nuestra barra**
```
[bar/vpn_bar]
inherit = bar/main
width = 12%
height = 30
offset-x = 16%
offset-y = 15
#background = ${color.bg}
background = #aa1a1b26
foreground = ${color.white}
bottom = false
padding = 1
;padding-top = 2
module-margin-left = 0
module-margin-right = 0
;modules-left = date sep mpd
modules-center = vpn_status     
wm-restack = bspwm
```
**Debe quedar como aparece en la siguiente imagen**
![[Pasted image 20260527232525.png]]

**Definimos nuestro modulo para vpn_status**
```
[module/vpn_status]
type = custom/script
interval = 2
exec = ~/.config/scripts/vpn_status.sh
```
**Se debe ver como en la imagen a continuación**
![[Pasted image 20260527232828.png]]

**Creamos el script para poder mostrar la ip de la vpn**
```
nano ~/.config/scripts/vpn_status.sh
```
**pegamos el contenido del script**
```
#!/bin/sh

IFACE=$(/usr/sbin/ifconfig | grep tun0 | awk '{print $1}' | tr -d ':')

if [ "$IFACE" = "tun0" ]; then
    echo "%{F#1bbf3e}󱙳 %{F#ffffff}$(/usr/sbin/ifconfig tun0 | grep "inet " | awk '{print $2}')%{u-}"
else
    echo "%{F#1bbf3e}󱢺 %{u-} Disconnected"
fi
```
**Guardamos y damos permisos de ejecución**
```
chmod +x ~/.config/scripts/vpn_status.sh
```

**Ahora agregaremos la barra del target**
```
nano ~/.config/polybar/launch.sh
```
**Agregamos en las barras de la derecha nuestra barra del target**
```
polybar target_to_hack -c ~/.config/polybar/current.ini &
```
**Debe de quedar como en la imagen**
![[Pasted image 20260528005942.png]]

**Ahora definimos la barra en current.init**
```
nano ~/.config/polybar/current.ini
```
**Dentro del archivo current.ini filtramos por bar/vpn_bar y hacemos espacio arriba de esto para poner la configuración de nuestra barra del target**
```
[bar/target_to_hack]
inherit = bar/main
width = 12%
height = 30
offset-x = 84.5%
offset-y = 15
#background = ${color.bg}
background = #aa1a1b26
foreground = ${color.white}
bottom = false
padding = 1
;padding-top = 2
module-margin-left = 0
module-margin-right = 0
;modules-left = date sep mpd
modules-center = target_module  
wm-restack = bspwm
```
**Debería haber qudado de la siguiente forma**
![[Pasted image 20260528010711.png]]

**Ahora vamos al final del archivo donde están los modulos y agregamos el nuestro para la barra del target**
```
nano ~/.config/polybar/current.ini
```

```
[module/target_module]
type = custom/script
interval = 2
exec = ~/.config/scripts/victim_to_hack.sh
```

**Debería quedar como en la imagen**

![[Pasted image 20260528011038.png]]

**Creamos el script victim_to_hack.sh**
```
nano ~/.config/scripts/victim_to_hack.sh
```
**Agregamos el siguiente contenido al script**
```
#!/bin/bash

ip_address=$(/bin/cat /home/magnetist/.config/bin/target | awk '{print $1}')
machine_name=$(/bin/cat /home/magnetist/.config/bin/target | awk '{print $2}')

if [ $ip_address ] && [ $machine_name ]; then
    echo "%{F#e51d0b}󰓾 %{F#ffffff}$ip_address%{u-} - $machine_name"
else
    echo "%{F#e51d0b}󰓾 %{u-}%{F#ffffff} No target"
fi
```
**Damos permisos de ejecución a nuestro script**
```
chmod +x ~/.config/scripts/victim_to_hack.sh
```
**Creamos la carpeta bin en .config en donde estara la función settarget**
```
mkdir ~/.config/bin
```
**Creamos el archivo target en donde estara la ip al momento de usar la funcion settarget**
```
touch ~/.config/bin/target
```
**Agregamos la siguiente función al final de nuestro archivo .zshrc**
```
# SetTarget Polybar Function
function settarget(){
    ip_address=$1
    machine_name=$2
    echo "$ip_address $machine_name" > /home/magnetist/.config/bin/target
}
```
**También agregamos la siguiente función al final de nuestro archivo .zshrc**

```
# ClearTarget Polybar Function
function cleartarget(){
        echo '' > /home/magnetist/.config/bin/target
}
```

**Recargamos bspwm**

**Ahora configuramos la barra del medio precisamente el color de la ventana en la que nos situamos**

```
nano ~/.config/polybar/workspace.ini
```
**Estando dentro del archivo workspace.ini filtramos por la cadena label-active-foreground y cambiamos el color de la siguiente forma en este caso le pusimos color red**
![[Pasted image 20260528015230.png]]

**Ahora estando dentro del mismo archivo ~/.config/polybar/workspace.ini filtramos por la cadena label-occupied-foreground configuramos el color de las ventanas que estan ocupadas de la siguiente forma**
![[Pasted image 20260528015452.png]]

**Añadimos la función extractports al .zshrc**
```
nano ~/.zshrc
```
**Agregamos al final del archivo .zshrc**

```
# Extract nmap information
function extractPorts(){
	ports="$(cat $1 | grep -oP '\d{1,5}/open' | awk '{print $1}' FS='/' | xargs | tr ' ' ',')"
	ip_address="$(cat $1 | grep -oP '\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}' | sort -u | head -n 1)"
	echo -e "\n[*] Extracting information...\n" > extractPorts.tmp
	echo -e "\t[*] IP Address: $ip_address"  >> extractPorts.tmp
	echo -e "\t[*] Open ports: $ports\n"  >> extractPorts.tmp
	echo $ports | tr -d '\n' | xclip -sel clip
	echo -e "[*] Ports copied to clipboard\n"  >> extractPorts.tmp
	cat extractPorts.tmp; rm extractPorts.tmp
}
```

**Añadimos la función mkt al .zshrc**
```
nano ~/.zshrc
```

**Agregamos al final del archivo .zshrc**

```
# Función para crear directorios:
function mkt(){
    mkdir {nmap,content,exploits,scripts}
}
```

## Capitulo 9

**Vamos a instalar una pequeña utilidad fzf vamos al siguiente repo de github fzf es un buscador interactivo en terminal (“fuzzy finder”).**
```
https://github.com/junegunn/fzf
```

**Nos vamos a tabla de contenido y hacemos click en installation**

![[Pasted image 20260528211938.png]]

**Ahora buscamos Using git y copiamos los comandos hay que hacerlo con el usuario no privilegiado y despues como root**
![[Pasted image 20260528212143.png]]
**Copiamos y pegamos para instalar**
```
git clone --depth 1 https://github.com/junegunn/fzf.git ~/.fzf
~/.fzf/install
```

**Ahora hacemos lo mismo pero nos ponemos como root**
```
sudo su
```
**Instalamos**
```
git clone --depth 1 https://github.com/junegunn/fzf.git ~/.fzf
~/.fzf/install
```

**Atajos de fzf**
==`Ctrl + T` → busca archivos/directorios y pega la ruta automáticamente en la terminal.==
==`Ctrl + R` → busca en el historial de comandos de forma interactiva.==


## Capitulo 10
**Neovim**

Neovim es un editor de texto extensible basado en Vim, diseñado para mejorar la eficiencia en la edición de código y la experiencia del usuario. Se desarrolló como una bifurcación de Vim con el objetivo de modernizar el código base, introducir mejoras en la arquitectura y facilitar la contribución de la comunidad. Neovim añade características como una API mejorada para plugins y soporte integrado para ejecutar procesos de fondo asíncronos, lo que permite una experiencia más fluida y rica en características sin bloquear la interfaz del usuario mientras se ejecutan tareas complejas.

**NVChad**

NVChad es un framework de configuración para Neovim que ofrece una experiencia de usuario mejorada y una suite de características prediseñadas. Es conocido por su interfaz de usuario estéticamente agradable y por su enfoque en la simplicidad y la eficiencia. NVChad viene preconfigurado con una serie de plugins cuidadosamente seleccionados y configuraciones optimizadas que abordan tanto la funcionalidad como la visualización. Esto incluye soporte para temas de color, gestión de buffers mejorada, autocompletado inteligente, y mucho más, todo ello manteniendo un rendimiento rápido. NVChad está diseñado para ser fácil de instalar y configurar, ofreciendo a los usuarios una plataforma robusta sobre la cual pueden construir o adaptar según sus necesidades específicas.

Ambas herramientas están diseñadas para complementarse entre sí, donde Neovim proporciona el entorno base y NVChad aprovecha y amplía sus capacidades, facilitando una experiencia de usuario altamente personalizada y eficiente para programadores y editores de texto.

**Configuración e integración de NVchad en Neovim**

**Vamos al sitio oficial de nvchad**
```
https://nvchad.com/
```
![[Pasted image 20260528222107.png]]

**Antes que nada desintalamos nvim**
```
sudo apt remove neovim
```
**Nos clonamos el repo de nvchad**
```
git clone https://github.com/NvChad/starter ~/.config/nvim
```
**Ahora instalamos neovim ya que lo habíamos desintalado recientemente pero esta vez lo instalamos en su última versión vamos al repositorio oficial**
 
```
https://github.com/neovim/neovim
```

**Click en los releases**
![[Pasted image 20260528223306.png]]
**Y descargamos**
![[Pasted image 20260528223502.png]]

**Movemos de descargas el nvim a /opt revisar bien el nombre del archivo**
```
 sudo mv /home/magnetist/Descargas/nvim-linux-x86_64\ \(1\).tar.gz /opt/
```
**Estando como root nos movemos a /opt y descomprimimos el nvim**
```
cd /opt && gunzip nvim-linux-x86_64\ \(1\).tar.gz
```
**Le hacemos un tar al archivo descomprimido con extensión tar*
```
tar -xf 'nvim-linux-x86_64 (1).tar'
```
**Entramos al directorio descomprimido  nvim-linux-x86_64/bin/**
```
cd nvim-linux-x86_64/bin/
```
**Ahora ponemos la ruta del nvim en nuestro path en el archivo .zshrc**
```
nano ~/.zshrc
```

**Pegamos al final del path nuestra ruta** 
```
:/opt/nvim-linux-x86_64/bin
```
**Debe quedar como en la imagen**
![[Pasted image 20260528225733.png]]

**Ahora recargamos**
```
source ~/.zshrc
```
**Ejecutamos nvim como usuario no privilegiado para comenzar la instalación de nvchad**
```
nvim
```

**Cuando termine de instalar se vera como en la imagen**
![[Pasted image 20260528230031.png]]

**Ahora para salir presionamos esc y escribimos dos puntos :q**

**Para ocultar sugerencias cuando estamos escribiendo en nvim pode usar el atajo ctrl + e**

**Ahora instalamos nvchad para el usuario root, simplemente nos ponemos como root y ejecutamos nvim**

```
sudo su
```

**ejecutamos siendo root**
```
git clone https://github.com/NvChad/starter ~/.config/nvim && nvim
```

**Para cambiar el tema de neovim presionamos esc espacio th y elegimos un tema**
![[Pasted image 20260528231533.png]]

**Para abrir el nvim-tree presionamos ctrl + n**
![[Pasted image 20260528231901.png]]

**Para abrir el buscador de archivos en neovim presionamos esc espacio ff**
![[Pasted image 20260528233637.png]]

**Para crear un archivo en nvim presionamos ctrl + n nos situamos en el directorio donde queremos crear el archivo y presionamos a y nombramos nuestro archivo**

**Para eleminar un archivo con nvim presionamos ctrl +n no situamos en el archivo que queremos borrar y presionamos d**

**Para renombrar un archivo  con nvim presionamos ctrl + n nos situamos en el archivo que queremos renombrar y presionamos n**

**Si queremos copiar un archivo con nvim presionamos ctrl + n nos situamos en el archivo y presionamos c para copiarlo y luego lo pegamos en donde queramos con la tecla p**

**Si en un archivo grande queremos ver una parte de arriba y una parte de abajo del archivo presionamos esc : sp y enter**

**Para ver los atajos en nvim presionamos esc espacio ch**

**Para abrir una terminal en nvim presiomamos esc espacio h**

**Ahora estando como usuario estandar del sistema (usuario normal sin privilegios) vamos a cambiar el tema de rofi creamos el directorio de rofi primeramente**
```
mkdir -p ~/.config/rofi/themes
```
**Nos clonamos el repositorio de los temas de rofi**
```
cd /home/magnetist/Descargas
git clone https://github.com/newmanls/rofi-themes-collection.git
```
**Copiamos los temas a nuestra carpeta de rofi themes**
```
cp -r /home/magnetist/Descargas/rofi-themes-collection/themes/* ~/.config/rofi/themes
```
**Ahora ejecutamos lo siguiente para seleccionar el tema de rofi que queremos**
```
rofi-theme-selector
```

**Seleccionamos el tema que queramos con alt  + a**

**Ahora vamos a instalar una herramienta que nos permite bloquear la pantalla la herramienta se llama i3lock la instalamos de la siguiente manera**

```
sudo apt install i3lock
```
**Ahora vamos a instalar i3lock fancy que deberíamos tener ya todas las dependencias instaladas vamos al siguiente repo**

```
https://github.com/meskarune/i3lock-fancy
```
**Nos indican como tenemos que instalarlo**
![[Pasted image 20260529003745.png]]

**Estando como usuario sin privilegios nos clonamos el reporsitorio**
```
cd /home/magnetist/Descargas
git clone https://github.com/meskarune/i3lock-fancy.git
```

**Entramos en el directorio y ejecutamos make**
```
cd i3lock-fancy
sudo make install
```

**Ahora si ejecutamos el siguiente comando estaremos bloqueando la pantalla**
```
i3lock-fancy
```

**Ahora lo que queremos crear un atajo de esto en el archivo sxhkdrc**
```
nano ~/.config/sxhkd/sxhkdrc
```
**Nos vamos hasta el final del todo en el archivo y definimos nuestro atajo para bloquear la pantalla**
```
#Lock screen
super + shift + x
    /usr/bin/i3lock-fancy
```
**Recargamos la configuración de sxhkd presionando super + esc (tecla windows + tecla esc) y probamos nuestro atajo para bloquear la pantalla**
