# Bookmarks

# Projeto desenvolvido com Django e Python.

Tecnologias
Python 3.12
Django
SQLite3

## Instalação ##
## - Ativar ambiente virtual ##
source venv/bin/activate

## Instalar dependências ##
pip install -r requirements.txt

# Banco de dados
python manage.py makemigrations
python manage.py migrate

# Executar projeto
python manage.py runserver

# Executar projeto com https
python manage.py runserver_plus \
--cert-file certificado.crt \
--key-file certificado.key

__________________________________________________________________________________
# Config e senhas de Admin
Username: Admin
Email: Admin@admin.com
Password: 12345678