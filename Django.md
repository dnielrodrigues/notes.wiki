# Environment

### python install

mac: ```vêm de fábrica.```  
linux: ```???```

### pip install
mac: ```sudo easy_install pip```  
linux: ```???```

### virtualenv install
mac: ```sudo pip install  virtuale```  
linux: ```???```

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
    'core',
]
```

* ...




