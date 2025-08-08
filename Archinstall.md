### Poner layout del teclado
```
localectl --no-convert set-x11-keymap es
```
```
localectl --no-convert set-x11-keymap la-latin1
```
### Checkear UEFI
```
cat /sys/firmware/efi/fw_platform_size
```
Resultado esperado 64 o 32

### Instalar chaotic aur
Chaotic-AUR es un repositorio no oficial para Arch Linux que proporciona paquetes precompilados, facilitando la instalación de software que normalmente requiere compilación desde el código fuente en el AUR (Arch User Repository).

[Guia](https://aur.chaotic.cx/docs)


### Usar reflecto para evitar time out en los mirrors
```
sudo pacman -S reflector

reflector --latest 10 --protocol https --sort rate | sudo tee /etc/pacman.d/mirrorlist
```

### Paquetes habituales
```
sudo pacman -S fzf zoxide bat btop fastfetch tldr duf inxi
```

### Paquetes hyprland
```
sudo pacman -S hyprland hyprlock hypridle hyprshot hyprsunset
```
Barra, lanzador y centro de notificaciones
```
sudo pacman -S waybar wofi swaync
```
[Swaync](https://github.com/ErikReider/SwayNotificationCenter)

### Fuentes
```
sudo pacman -S ttf-jetbrains-mono ttf-zed-mono-nerd
```

### Clipboard Manager
```
sudo pacman -S clipse
```
[clipse](https://github.com/savedra1/clipse)

### Ranger y previsualizacion de imagen con kitty
Requiere estos cambios en el rc.conf
```
set preview_images true
set preview_images_method kitty
```
y esta dependencia
```
sudo pacman -S python-pillow
```

## Instalacion de yazi (por defecto tiene previsualizaciones)
```
sudo pacman -S yazi ffmpeg 7zip jq poppler fd ripgrep fzf zoxide resvg imagemagick
```

## Zathura (visor PDFs)
```
sudo pacman -S zathura zathura-pdf-mupdf zathura-djvu zathura-ps
```

## Teclado
```/etc/vconsole.conf```
```
KEYMAP=la-latin1
XKBLAYOUT=latam
XKBMODEL=pc105
XKBOPTIONS=terminate:ctrl_alt_bksp
```
Hyprld
```
input {
    kb_layout = latam
    kb_variant =
    kb_model = pc105
    kb_options = terminate:ctrl_alt_bksp
    kb_rules = evdev
```

```/etc/locale.conf```
```
LANG=es_AR.UTF-8
KEYMAP=la-latin1
XKBLAYOUT=latam
```

## Fix githug-desktop blurry (o cualquier app que use electro)
```
# Antes:
Exec=/usr/bin/github-desktop --uri=%U

# Despues:
Exec=/usr/bin/github-desktop --enable-features=UseOzonePlatform --ozone-platform=wayland --uri=%U
```

### Links:
https://gist.github.com/mjkstra/96ce7a5689d753e7a6bdd92cdc169bae