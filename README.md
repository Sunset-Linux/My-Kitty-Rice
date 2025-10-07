Claro, he actualizado el README para que apunte directamente a tu repositorio y he eliminado la sección de prerrequisitos de fuentes, como solicitaste.

Aquí tienes el archivo actualizado, listo para que lo copies y pegues en tu repositorio.

My Kitty Rice
Este repositorio contiene mis archivos de configuración personales para el emulador de terminal Kitty y la herramienta de información del sistema Fastfetch.

📜 Descripción
Estos archivos están diseñados para ofrecer una experiencia de terminal visualmente agradable y funcional. La configuración de Kitty incluye un tema de color específico y atajos de teclado, mientras que Fastfetch está configurado para mostrar la información del sistema de manera limpia y organizada.

⚙️ Prerrequisitos
Asegúrate de tener instalados los siguientes programas antes de aplicar esta configuración:

Kitty Terminal

Fastfetch

🚀 Instalación
Puedes instalar estas configuraciones siguiendo estos sencillos pasos.

Clona el repositorio en tu máquina local:

Bash

git clone https://github.com/Sunset-Linux/My-Kitty-Rice.git
Navega al directorio clonado:

Bash

cd My-Kitty-Rice
Copia las carpetas de configuración a tu directorio ~/.config. Este comando respaldará cualquier configuración existente que tengas, añadiendo .bak al final del nombre para evitar sobreescribirla.

Bash

# Respalda y copia la configuración de Kitty
mv ~/.config/kitty ~/.config/kitty.bak 2>/dev/null
cp -r kitty ~/.config/

# Respalda y copia la configuración de Fastfetch
mv ~/.config/fastfetch ~/.config/fastfetch.bak 2>/dev/null
cp -r fastfetch ~/.config/
