<h1 align="center" id="topico1">🔷 Instalar/Configurar 🔷</h1>

<br>
🔹 Podemos começar a configurar o django criando um ambiente virtual com o seguinte comando:

    python3 -m venv .venv

<br>
<br>
🔹 Com a venv criada, devemos iniciá-la com o comando:

    . .venv/bin/activate

<br>
<br>
🔹 E, daí, instalar o Django:

    pip install django

<br>
<br>
🔹 Com o Django instalado, podemos dar início ao nosso projeto com o comando:

    django-admin startproject mysite .

É necessário incluir o ponto no fim do comando para que a estrutura de arquivos seja gerada no seu diretório atual.

<br>
<br>
🔹 Os comandos anteriores criam esta estrutura de diretórios:

<br>
<div align="center">
    <img src="https://github.com/romulodeoliveira/Phonebook-Django/blob/main/wiki-img/img01.png">
</div>

<br>
<br>
🔹 Para rodar o servidor de desenvolvimento, executamos o seguinte comando:

    python manage.py runserver

Executando o comando acima, você verá uma saída parecida com esta:

<br>
<div align="center">
    <img src="https://github.com/romulodeoliveira/Phonebook-Django/blob/main/wiki-img/img02.png">
</div>

<br>
Com isso você pode visitar a página inicial do servidor de desenvolvimento pelo link: http://127.0.0.1:8000/

<br>
<br>
🔹 Para criar seu aplicativo, verifique se você está no mesmo diretório que o arquivo "manage.py" e digite o comando:

    python manage.py startapp phonebook

Note que "phonebook" é o nome da minha aplicação. Você deve substituí-lo pelo nome que desejar.

<br>
O Comando acima cria uma nova estrutura de diretórios:

<br>
<div align="center">
    <img src="https://github.com/romulodeoliveira/Phonebook-Django/blob/main/wiki-img/img03.png">
</div>

É essa estrutura que abrigará o seu aplicativo.
