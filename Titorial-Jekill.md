## ¿Qué es Jekyll?
En pocas palabras, es un generador de webs estático

## ¿...?

## ¿Qué necesito para poder usar Jekyll?
Jekyll se basa en el lenguaje Ruby, por lo que deberemos de tenerlo instalado en nuestro equipo

## ¿Cómo instalo Ruby en Windows?
La forma más sencilla es hacer uso de "Chocolatery" un gestor de paquetes para Windows y a partir de el, instalamos Ruby.

    @powershell -NoProfile -ExecutionPolicy Bypass -Command "iex ((new-object net.webclient).DownloadString('https://chocolatey.org/install.ps1'))" && SET PATH=%PATH%;%ALLUSERSPROFILE%\chocolatey\bin

    choco install ruby -y

## ¿Cómo lo instalo en Mac?
XCode command line tools
    xcode-select --install
Homebrew
    brew install rbenv ruby-build