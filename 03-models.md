<h2 align="center" id="topico4">🔷 Models 🔷</h2>

<br>
🔹 Anteriormente vimos sobre os apps instalados. Antes de podermos utilizá-los devemos realizar as migrações das aplicações para o nosso banco de dados. Podemos fazer isso usando o seguinte comando:

    python manage.py migrate

<br>
🔹 Esse comando olha para o INSTALED_APPS e cria todas as tabelas necessárias no banco de dados de acordo com as configurações do arquivo settings.py. Com isso podemos ver a saída:

<br>
<div align="center">
    <img src="https://github.com/romulodeoliveira/Phonebook-Django/blob/main/wiki-img/img09.png">
</div>

<br>
🔹 Agora vamos definir nossos models, o layout do banco de dados. Quero que minha aplicação guarde o nome, sobrenome, empresa, cargo, e-mail, telefone, aniversário e observação do contato. Alguns desses campos não são obrigatórios. Esses conceitos são representados por classes no python:

<br>
<div align="center">
    <img src="https://github.com/romulodeoliveira/Phonebook-Django/blob/main/wiki-img/img10.png">
</div>

<br>
<div align="center">
    <img src="https://github.com/romulodeoliveira/Phonebook-Django/blob/main/wiki-img/img27.png">
</div>

<br>
🔹 Você pode encontrar mais sobre models na documentação oficial do django:
<br>🔗 https://docs.djangoproject.com/pt-br/4.1/topics/db/models/

<br>
🔹 Após isso podemos informar ao Python que fizemos algumas mudanças nos nossos models e que gostaríamos que as informações fossem armazenadas como migrações. As migações são como o Python armazena as alterações em seus models.

    python manage.py makemigrations phonebook

<br>
🔹 Se você quiser ver o código sql das migrações, execute:

    python manage.py sqlmigrate phonebook 0001

<br>
<div align="center">
    <img src="https://github.com/romulodeoliveira/Phonebook-Django/blob/main/wiki-img/img11.png">
</div>

<br>
🔹 Agora execute o seguinte comando para criar essas tabelas no seu banco de dados:

    python manage.py migrate
