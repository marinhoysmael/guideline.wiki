# Etapas Principais: 

Acessar um terminal de comando.

Obter a lista de dispositivos

**$ adb devices**

Conectar o shell ao dispositivo

**$ adb shell   (ou adb -s emulator-xxxx shell)**

Navegar até a pasta que contém o banco de dados

**$ cd data/data/<pacote do projeto>/databases/**

Execute o comando sqlite3 para acessar o banco de dados

**$ sqlite3 database.db**

_(para saber o nome do banco use o comando $ ls -l) _
 
_**Use os comandos do sqlite para fazer operações no banco**_

https://www.sqlite.org/cli.html