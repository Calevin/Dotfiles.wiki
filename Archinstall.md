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


### Links:
https://gist.github.com/mjkstra/96ce7a5689d753e7a6bdd92cdc169bae