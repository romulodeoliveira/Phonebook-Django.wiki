<h2 align="center" id="topico5">🔷 Admin 🔷</h2>

<br>
🔹 Agora devemos criar nosso usuário administrador:

    python manage.py createsuperuser

<br>
🔹 Digite o nome de usuário desejado e pressione enter. Em seguida, você será solicitado a fornecer o endereço de e-mail desejado. A etapa final é inserir sua senha. Você será solicitado a inserir seu senha duas vezes, a segunda vez como uma confirmação da primeira.

<br>
🔹 Inicie o servidor de desenvolvimento:

    python manage.py runserver

<br>
🔹 Agora abra o link e entre como administrador: http://127.0.0.1:8000/admin/

<br>
<div align="center">
    <img src="https://github.com/romulodeoliveira/Phonebook-Django/blob/main/wiki-img/img12.png">
</div>

<br>
🔹 E esta seá a tela após a autenticação:

<br>
<div align="center">
    <img src="https://github.com/romulodeoliveira/Phonebook-Django/blob/main/wiki-img/img13.png">
</div>

<br>
🔹 Para que o nosso aplicativo apareça na interface de admin, precisamos modificar o arquivo phonebook/admin.py:

<br>
<div align="center">
    <img src="https://github.com/romulodeoliveira/Phonebook-Django/blob/main/wiki-img/img14.png">
</div>

<br>
🔹 Agora a opção da nossa model já aparece na interface:

<br>
<div align="center">
    <img src="https://github.com/romulodeoliveira/Phonebook-Django/blob/main/wiki-img/img15.png">
</div>

<br>
🔹 Clique em contatos e você poderá ver uma tela parecida com esta:

<br>
<div align="center">
    <img src="https://github.com/romulodeoliveira/Phonebook-Django/blob/main/wiki-img/img16.png">
</div>

<br>
🔹 Dai no canto superior direito há um botão "adicionar contato". Clique nele e você poderá preencher as informações:

<br>
<div align="center">
    <img src="https://github.com/romulodeoliveira/Phonebook-Django/blob/main/wiki-img/img17.png">
</div>

<br>
🔹 Após a adição do contato:

<br>
<div align="center">
    <img src="https://github.com/romulodeoliveira/Phonebook-Django/blob/main/wiki-img/img18.png">
</div>

<br>
🔹 Também é possível editar o contato:

<br>
<div align="center">
    <img src="https://github.com/romulodeoliveira/Phonebook-Django/blob/main/wiki-img/img19.png">
</div>

<br>
🔹 Você pode encontrar mais sobre admin na documentação oficial do django:
<br>🔗 https://docs.djangoproject.com/pt-br/4.1/ref/contrib/admin/

<br>
🔹 Como os unicos campos requeridos são o nome e o número de telefone, resolvi criar uma pequena validação para o número. Atualizando o arquivo phonebook/models.py:

<br>
<div align="center">
    <img src="https://github.com/romulodeoliveira/Phonebook-Django/blob/main/wiki-img/img20.png">
</div>

<br>
🔹 Caso queira criar essa validação, deve executar o <code>makemigration</code> e <code>migrate</code> novamente. Assim fica a interface de administrador quando o usuário tenta inserir caracteres não numéricos:

<br>
<div align="center">
    <img src="https://github.com/romulodeoliveira/Phonebook-Django/blob/main/wiki-img/img21.png">
</div>

<br>
🔹 Você pode encontrar mais sobre validações na documentação oficial do django:
<br>🔗 https://docs.djangoproject.com/en/4.1/ref/validators/
