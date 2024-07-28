# :question: Tutorial

Aquí encontrarás un breve resumen de cómo funciona la sintaxis del lenguaje. Más abajo encontrarás la <a href="#book-lista-de-comandos">lista completa</a> de comandos.

## Sintaxis

### :page_facing_up: Archivos

Existen comandos que requieren un archivo como argumento, como por ejemplo 'view', que permite visualizar su contenido.
Para pasar como argumento el archivo escribes su nombre con o sin comillas dobles (""), ambas formas son válidas.
    
    view archivo.txt
    view "archivo.txt"

En caso de que el nombre del archivo contenga espacios, deberás escribirlo con comillas dobles obligatorialemnte.

    view "Mi archivo de texto.txt"

La extensión es opcional, puedes manipular archivos sin extensión sin ningún problema.

    view archivo


### :open_file_folder: Directorios

Para los directorios aplica la misma regla.

    cd ruta/directorio
    cd ruta
    cd "Ruta directorio/Con espacios"


### :memo: Utilitarios

La mayoría de estos comandos no requiere ningún argumento, puesto que realizan funciones generales sin afectar ningún archivo o directorio.

    back
    clear
    exit


Salvo 2 excepciones, que pueden llevar opcionalmente banderas o 'flags'. Dichos comandos son list (o 'ls' en su forma corta) y help.

Para el caso de ls/list, comando que lista todo lo que esté en el directorio actual, puede llevar las flags '-f' y '-d' para listar únicamente archivos o directorios respectivamente.

    list
    list -f
    ls -d

Para el caso de help, tiene las flags '-f', '-d', y '-u'. Puedes encontrar más información de estas flags <a href="#flags">aquí.</a>

    help
    help -u

Adicionalmente, puedes escribir un comando seguido de 'help' para ver más información sobre dicho comando. Actualmente los únicos comandos que tienen esta opción son 'help' y 'list'

    help help
    help list


Las funciones 'info' y 'write' reciben una línea de texto como argumento, la cual debe estar escrita entre comillas dobles ("")

    info "Hello world"
    write file.txt "Hello world"