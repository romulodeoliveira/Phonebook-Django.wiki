<h2 align="center" id="topico2">🔷 settings.py 🔷</h2>

<br>
<br>
🔹 Agora registre seu aplicativo no mysite/settings.py:

<br>
<div align="center">
    <img src="https://github.com/romulodeoliveira/Phonebook-Django/blob/main/wiki-img/img04.png">
</div>

<br>
<br>
🔹 Aproveitando que estamos no arquivo settings.py, vamos aproveitar para configurar outras informações:

<br>
<br>
🔹 Timezone e linguagem são definidas no fim do arquivo.

<br>
<div align="center">
    <img src="https://github.com/romulodeoliveira/Phonebook-Django/blob/main/wiki-img/img05.png">
</div>

Encontrei um repositório muito interessante que fala um pouco sobre o timezone, sem falar que no próprio arquivo há um link (possível ver no print acima) que leva a documentação oficial:

<br>
@marinho
<br>
🔗 https://github.com/marinho/aprendendo-django/blob/master/apendice-09-fusos-horarios.md

<br>
<br>
🔹 Para subir o projeto para o GitHub, criei um arquivo chamado testing.py e guardei lá algumas informações mais sensíveis — como a chave secreta e informações sobre o meu banco de dados. Então importei as variáveis que usaria do testing no início do settings.

<br>
<div align="center">
    <img src="https://github.com/romulodeoliveira/Phonebook-Django/blob/main/wiki-img/img06.png">
</div>

<br>
E ficaram assim:

<br>
<div align="center">
    <img src="https://github.com/romulodeoliveira/Phonebook-Django/blob/main/wiki-img/img07.png">
    <img src="https://github.com/romulodeoliveira/Phonebook-Django/blob/main/wiki-img/img08.png">
</div>

<br>
<br>
🔹 Para o meu banco de dados usei o MariaDB. Se você quiser usar o MariaDB ou MySQL, pode usar algo parecido com:

    DATABASES = {
        'default': {
            'ENGINE': 'django.db.backends.mysql',
            'NAME': 'seu_projeto',
            'USER': 'seu_usuário_do_banco_de_dados',
            'PASSWORD': 'sua_senha',
            'HOST': 'localhost',
            'PORT': '3306',
        }
    }

Mas é necessário instalar o driver mysqlclient que é uma interface para o servidor de banco de dados MySQL/MariaDB que fornece uma API do servidor de banco de dados Python.

    pip install mysqlclient

<br>
🔹 Para que o django também reconheça a pasta de templates, importei a biblioteca OS e fiz a seguinte modificação na lista TEMPLATES:

<br>
<div align="center" id="templates">
    <img src="https://github.com/romulodeoliveira/Phonebook-Django/blob/main/wiki-img/img23.png">
</div>
