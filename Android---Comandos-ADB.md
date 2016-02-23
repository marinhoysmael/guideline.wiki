# Comandos Android Debug Bridge

_[Primeiramente é necessário instalar a ferramenta no sistema operacional]_

Linux: 

**$ sudo apt-get install android-tools-adb**

_[Para utilizar o ADB é necessário conectar-se a um dispositivo, assim poderá enviar comandos diretamente para o dispositivo via terminal]_

1. **Listar dispositivos:** $ adb devices

1. **Conectar a um dispositivo:** $ adb -s (serial device) shell


_[Após conectado ao dispositivo os seguintes comandos são aceitos]_

* **Deletar APK:**
$ pm uninstall (pacote_da_aplicacao)

* **Inserir comando do teclado:**
$ input keyevent (key_event_code)

* **Inserir texto no dispositivo:**
$ input text 'texto'

* **Parar Aplicação:**
$ am force-stop (pacote)
