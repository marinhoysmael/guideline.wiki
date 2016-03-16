# Comandos Linux

* Identificar Processo java: 

* * **$ ps xa | grep java**

* Matar Processo: 

* * **$ kill -9 _(numero processo)_**

* Restartar interface Unity e Compiz

Passo 1. Abra um terminal (Usando o Dash ou pressionando as teclas CTRL+ALT+T);
Passo 2. Atualize o APT com o comando:


* **$ dconf reset -f /org/compiz/**


Passo 3. Depois disso, execute o comando abaixo para reiniciar Unity:

* **$ setsid unity**


Passo 4. Para receber de volta o conjunto padrão de ícones do lançado dor Unity, execute o comando abaixo e, em seguida, feche a sessão atual e faça login novamente;

* * **$ unity --reset-icons

Pronto!. Agora seu ambiente de trabalho Unity e os efeitos do compiz devem estar de volta as configurações originais.

