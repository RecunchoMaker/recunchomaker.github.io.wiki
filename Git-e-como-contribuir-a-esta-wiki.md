# Git e como contribuir a esta wiki

Este documento está pensado para introducir aos membros ao manexo de git e cómo usalo de forma segura para contribuir a esta wiki, partindo de que non se ten ningún coñecemento deste sistema.

## Qué e Git

Git é unha ferramenta de control de versións, que en poucas palabras permite a unha comunidade contribuir de forma simultánea a un proxecto. Un proxecto non é maix que un conxunto de arquivos.

Ainda que git é maiormente utilizado para proxectos de software, na práctica pódese utilizar para calquera conxunto de documentos (como esta wiki).

## Conceptos
**Repositorio**: conxunto de arquivos que compoñen un proxecto
**Clonar**: facer unha copia dun repositorio ao noso propio ordenador

## Primeiros pasos
### Instalacion de git
Ainda que hay ferramentas que permiten un tipo de uso máis gráfico, recoméndase aprender os comandos básicos na terminal por dous motivos principais:
1. Permiten aos iniciados saber exactamente qué están facendo con cada comando, proporcionando un mellor coñecemento do proceso.
2. A instalación é moi sinxela o que nos permite preparar rápidamente un ordenador que non o teña instalado.

#### Instalación en Linux - distribucións con apt-get (ubuntu...)
O comando git está nos repositorios estándard, así que simplemente haberá que teclear nunha terminal:
$ sudo apt-get install git

#### Windows - ToDo

### Clonar un reposorio
Para empezar a traballar con un proxecto, descargamos o proxecto enteiro da web de git, o que se chama "clonar o repositorio". Por exemplo, para ver os arquivos desta wiki, abrimos unha terminal, e tecleamos:

$ git clone https://github.com/RecunchoMaker/recunchomaker.github.io.wiki.git 

Agora xa deberíamos ter nunha carpeta "recunchomaker.github.io.wiki" todos os arquivos que compoñen este proxecto

$ cd recunchomaker.github.io.wiki
$ ls
Equipo-T     tal      cualll

### Comprobar o estado da nosa copia

En calquera momento, se estamos situados nunha carpeta con un proxecto clonado de git, podemos ver en que estado se atopa a nosa copia con respecto a última versión que hay na web.

$ git status

Neste caso, supoñendo que acabamos xusto de clonar o repositorio e ninguén subiu ningunha modificación, nos debería dar a mensaxe "nothing to commit, working directory clean"

### Modificar un arquivo

Imos facer unha modificacion ao arquivo "probas-git.md"



Para clonar 


[REC01]: http://recunchomaker.org
[TIN01]: https://en.wikipedia.org/wiki/Tinkering
[WAT01]: Marcador-Waterpolo
