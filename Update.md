## Update
1. Inicie o virtualenv criado com o comando:
> $ source traceppenv/bin/activate

2. Baixe as atualizações via git
> cd tracepp

> $ git pull

3. Atualize o banco de dados (Necessário apenas se a atualização fez alguma modificação no banco de dados)
> python manage.py makemigrations

> python manage.py migrate

4. Reinicie o serviço do apache
