# Ambiente Dev

### python install
mac: ```vêm de fábrica.```  
linux: ```sudo apt-get install python```

### pip install
mac: ```sudo easy_install pip```  
linux:  
```
sudo apt-get install python-pip
sudo apt-get install build-essential libssl-dev libffi-dev python-dev
```

### virtualenv install
mac: ```sudo pip install  virtualenv```  
linux: ```sudo apt-get install python-venv```

### comandos PIP
Checar dependencias instaladas: ```pip freeze```  
Arquivo de listagem de dependencias: ```requirements.txt``` 

# Primeiro Projeto

* criar ambiente virtual:  
(cria a pasta com o nome do ambiente e o que for necessário dentro)  
```virtualenv nome_do_ambiente```

* entrar no ambiente virtual:  
(dentro da pasta do ambiente)  
```. bin/activate ```

* sair do virtualenv  
```deactivate```

* install django:  
```pip install django```

* criar projeto:  
(dentro da pasta do ambiente, já cria a pasta do projeto com tudo dentro)  
```django-admin startproject project_name```

* alterar no settings.py:  
```
LANGUAGE_CODE = 'pt-BR'
TIME_ZONE = 'America/Sao_Paulo'
STATIC_URL = '/static/'
STATIC_ROOT = os.path.join(BASE_DIR,'static')
```

* primeira migration: ```python manage.py migrate```

* primeiro start da aplicação: ```python manage.py runserver```

* primeiro modulo da aplicacao: ```python manage.py startapp core```

* setar primeiro modulo nas configuracoes:  
```
INSTALLED_APPS = [
    ...
    'nome_do_modulo',
]
```

* Criar o primeiro usuario (root):  
```python manage.py createsuperuser```

* Colocar no inicio de todo Model: ```# coding: utf-8```

* Após criar um model, migrar:  
```python manage.py makemigrations```  
```python manage.py migrate``` (novamente)


# Sobre URLs

sample_project/urls.py

Lembretes em regex:  
```
^  para inicio do texto
$  para o final do texto
\d para um digito
+  item anterior deve ser repetido ao menos uma vez
() capturar parte do padrao
```

# Atalhos para o manage.py

Criar o arquivo ```Makefile``` na mesma pasta do manage.py  
Exemplo de uso: ```make run```

Exemplo básico do arquivo:
```
clean:
	find . -name "*.pyc" -exec rm -rf {} \;
run:
	python manage.py runserver 0.0.0.0:8000
migrate:
	python manage.py migrate
migrations:
	python manage.py makemigrations
user:
	python manage.py createsuperuser
shell:
	python manage.py shell
```

# PostgreSQL

install: ```pip install psycopg2```

update settings.py:
```
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql_psycopg2',
        'NAME': 'meu_projeto_db',
        'USER': 'meu_projeto_db_user',
        'PASSWORD': 'nR9f9tw+sk5yLvROCQodPLqbyAdPKReal41FKvLB/qE=',
        'HOST': 'localhost',
        'PORT': '5432',
    }
}
```

# Links Úteis

- Django com postgre, nginx e gunicorn:  
https://www.digitalocean.com/community/tutorials/how-to-set-up-django-with-postgres-nginx-and-gunicorn-on-ubuntu-16-04

- Sincronizar models para banco legado:  
https://docs.djangoproject.com/pt-br/1.11/howto/legacy-databases/




