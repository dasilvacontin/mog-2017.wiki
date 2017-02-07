## `package.json`

e.g.

```json
{
  "name": "socket.io-example",
  "version": "1.0.0",
  "description": "Shows the basics of using Socket.io",
  "main": "index.js",
  "scripts": {
    "build": "browserify src/game.js -o public/bundle.js",
    "watch": "chokidar 'src/**/*.js' -c 'npm run build'",
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "author": "David da Silva <dasilvacontin@gmail.com>",
  "license": "MIT",
  "dependencies": {
    "@dasilvacontin/keyboard": "^1.0.2",
    "express": "^4.14.1",
    "morgan": "^1.8.0",
    "randomcolor": "^0.4.4",
    "socket.io": "^1.7.2"
  },
  "devDependencies": {
    "browserify": "^14.0.0",
    "chokidar-cli": "^1.2.0"
  }
}
```

Las 'fields' del `package.json` más relevantes para nuestro uso son:

- `scripts` (lista de comandos disponibles para la realización de diversas tareas)
- `dependencies` (lista de paquetes `require`ridos por nuestro programa / servidor / juego)
- `devDependencies` (lista de paquetes utilizados para el desarrollo de nuestro código)

Puedes leer una descripción completa de todas las fields en la [documentación de npm](https://docs.npmjs.com/files/package.json). La mayoría de ellas sólo son relevantes para código que se quiera publicar en [npm](npm) en forma de paquete.

## `$> npm init`

Inicializa el `package.json`. Para nuestro uso, los valores por defecto son suficiente.


## `$> npm install --save <package-name>`
> shortcut: `$> npm i -S <package-name>`

Instala un paquete de forma local en la carpeta `./node_modules`, y lo registra en las `dependencies` del `package.json`.

Este comando es el que utilizamos para instalar un paquete `require`rido por código de nuestro programa / servidor / juego. e.g. `express` y `socket.io`.


## `$> npm install --save-dev <package-name>`
> shortcut: `$> npm i -D <package-name>`

Instala un paquete de forma local en la carpeta `./node_modules`, y lo registra en las `devDependencies` del `package.json`.

Este comando es el que utilizamos para instalar paquetes que utilizamos para el desarrollo de nuestro código. e.g. `browserify` y `typescript`.

Son `devDependencies` aquellos paquetes que instalamos para utilizar su [CLI](CLI) en los `scripts` del `package.json`, y aquellos que *no* son `require`ridos desde el código de nuestra aplicación.

Los tests _no_ son considerados código de la aplicación, y por lo tanto aquellos paquetes que son utilizados sólo en los tests son `devDependencies`.

## `$> npm run`

Muestra todos los comandos declarados en la field `scripts` del `package.json`.

## `$> npm run <script-name>`

Ejecuta el comando especificado, que debería de estar declarado en la field `scripts` del `package.json`.

## Opcional

1. Añadir `./node_modules/.bin` al [PATH](PATH) para poder ejecutar manualmente aquellas [CLI](CLI)s que vengan incluidas en paquetes instalados:

   `export PATH="./node_modules/.bin:$PATH"`.

[npm]: http://npmjs.org/
[CLI]: https://en.wikipedia.org/wiki/Command-line_interface
[PATH]: https://en.wikipedia.org/wiki/PATH_(variable)