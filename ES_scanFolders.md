# About

Este método permite leer desde javascript el arbol de directorios comenzando desde un directorio, si seleccionas la raiz del sistema tienes que tener en cuenta que dependiendo del número de directorios y ficheros el proceso puede tomarse algunos minutos en completarse.

Funciona en Linux, MAC o Windows.

# Ejemplo de uso

```

const scanFolders = require('fs-hard-drive').scanFolders;
const scanFoldersInfo = require('fs-hard-drive').scanFoldersInfo;

let test = scanFolders('C:\\folder');

test
        .promise
        .then(() => {
            let testParsed = JSON.stringify(exports.scanFoldersInfo[test.key]);
            fs.writeFile('sample.json', testParsed, function (err) {
                if (err) throw err;
                console.log('Result saved!');
            });
        })
        .catch((err) => {
            console.log('err: ', err);
        });

console.log('Other task while scaning is working');

```

# Definiciones

El método retorna un objeto con dos propiedades

* promise: Controla cuando finaliza el scan
* key: Indice dentro de "scanFoldersInfo" para acceder a la información del scan.

Dentro de "scanFoldersInfo[key]" se define un objeto "Scan" con el resultado del mismo, puede ser consultado de mientras el proceso avanza.

## Scan (objeto)

* types: File type count thats appear in the scan
* global: object
* * files: num files finded
* * size: size in bytes
* * start: Date object
* * end: Date object
* tree: FolderInfo object

## FolderInfo (objeto)

* error
* info: objeto
* * files: int
* * size: int bytes
* folders: [FolderEntry]
* files: [FileEntry]
* others: [FileEntry]
* not_readable: [FileEntry]

## FolderEntry (objeto)

* error
* name: string
* path: string
* size: int bytes
* children: [FolderInfo]

## FileEntry (objeto)

* error
* name: string
* path: string
* size: int bytes

