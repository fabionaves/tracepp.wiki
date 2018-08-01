## Install
OBS: Considerando python versão maior que a 3.0, python3-venv e o GIT instalados no PC

1.  Crie o virtualenv que irá rodar o tracepp, com o commando:
> $ sudo python3 -m venv traceppenv

1.1 Para executar os comandos como root:
> $ sudo su

Se for windows:
> python -m venv traceppenv

2. Inicie o virtualenv criado com o comando:
> $ source traceppenv/bin/activate

Se for windows:
> traceppenv\Scripts\activate.bat

3. Entre na pasta criada:
> cd traceppenv/

4. Faça um clone do repositório GIT do tracepp, com o comando
> $ git clone https://github.com/fabionaves/tracepp.git

5. Acesse a pasta tracepp criada após a clonagem do repositório
> $ cd tracepp

6. Agora vamos instalar as dependências do Tracepp, com o comando:
> $ pip3 install -r requeriments.txt

7. Agora criamos o settings.py a partir do exemplo já disponibilizado no tracepp, para isso faça uma copia de tracepp/tracepp/settings_example.py  para tracepp/tracepp/settings.py  
> $ cp tracepp/tracepp/settings_example.py tracepp/tracepp/settings.py

8. Vamos criar o banco de dados SQLite utilizado pelo tracepp com o commando
> $ python3 tracepp/manage.py makemigrations

> $ python3 tracepp/manage.py migrate

9. Edite o arquivo settings.py para suas configurações.

10. Crie o usuário administrador do Tracepp
> $ python3 manage.py createsuperuser

11. Inicie o servidor:
> $ python3 tracepp/manage.py runserver

12. Feito isso é só acessar a URL  http://localhost:8000/project/list/add/ e configurar o projeto.









