# :book: NymaFE Wiki

Aquí encontrarás toda la información relacionada con el manejo de NymaFE.

## :paperclip: Enlaces útiles

* <a href="https://github.com/NymaXD/NymaFE/wiki/Tutorial">Tutorial</a>
* <a href="https://github.com/NymaXD/NymaFE/wiki/Lista-de-Comandos">Lista de comandos</a>
* <a href="https://github.com/NymaXD/NymaFE/tree/main/examples">Scripts</a>
* <a href="https://drive.google.com/file/d/1yovX1-__VWLA7BFbcRzmGpxnJRFRprOy/view?usp=sharing">Video tutorial</a>

# Instalación

NymaFE está disponible para Windows y Linux. Elige la guía correspondiente a tu sistema operativo.

## Windows

1. Descarga el instalador `nymafe_setup.exe` desde la carpeta [`/install`](https://github.com/NymaXD/NymaFE/tree/main/install) del repositorio.
2. Ejecútalo y sigue las instrucciones del asistente de instalación.
3. Una vez finalizada la instalación, puedes buscar NymaFE en el menú de inicio y ejecutarlo.

> **Nota:** si Windows muestra una advertencia de "aplicación no reconocida", selecciona **Más información** y luego **Ejecutar de todas formas**. Esto ocurre con instaladores que no tienen firma digital.

## Linux

Hay dos formas de obtener NymaFE.

### Opción A: clonar el repositorio

```bash
git clone https://github.com/NymaXD/NymaFE.git
cd NymaFE/install/Linux
```

### Opción B: descargar solo la carpeta Linux

Si no necesitas el repositorio completo, descarga únicamente la carpeta [`/install/Linux`](https://github.com/NymaXD/NymaFE/tree/main/install/Linux) y colócala donde prefieras.

### Dar permisos de ejecución

Desde la carpeta que contiene el archivo, ejecuta:

```bash
chmod +x nymafe
```

Después puedes iniciar NymaFE con:

```bash
./nymafe
```

## Verificación

Para comprobar que la instalación funciona, consulta la [lista de comandos](https://github.com/NymaXD/NymaFE/wiki/Lista-de-Comandos) o revisa el [video tutorial](https://drive.google.com/file/d/1yovX1-__VWLA7BFbcRzmGpxnJRFRprOy/view?usp=sharing).

## Problemas comunes

- **`Permission denied` al ejecutar en Linux:** falta el permiso de ejecución. Repite el comando `chmod +x nymafe`.
- **El archivo no se encuentra:** verifica que estás dentro de la carpeta correcta con `ls`.

