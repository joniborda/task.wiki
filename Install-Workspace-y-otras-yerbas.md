#Nodejs

Instalar [nodejs](https://nodejs.org/)

    #sudo apt-get install npm

Hacer un link symbolico:

    #ln -s /usr/bin/nodejs /usr/bin/node

#Npm

    #sudo apt-get install npm

#Sublime3

Instalar [Sublime3](http://www.sublimetext.com/3)
Habilitar el [package control](https://packagecontrol.io/installation)

#SublimeLinter
Presionar ctrl+shift+p, tipear Install Package e instalar:

*    1- SublimeLinter
*    2- SublimeLinter-jshint
*    3- SublimeLinter-jscs
*    4- JsHint

Crear un archivo en el raiz de su workspace .jshintrc para guardar la configuración de [jshint](https://github.com/victorporof/Sublime-JSHint#using-your-own-jshintrc-options)

    {
    // Details: https://github.com/victorporof/Sublime-JSHint#using-your-own-jshintrc-options
    // Example: https://github.com/jshint/jshint/blob/master/examples/.jshintrc
    // Documentation: http://www.jshint.com/docs/
    "browser": true,
    "esnext": true,
    "globals": {},
    "globalstrict": true,
    "quotmark": true,
    "undef": true,
    "unused": true
    }
