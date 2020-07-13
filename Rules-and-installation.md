# Rules

## Push 
Check your commits with attention.
Push only in your branches. Call them as your nickname. DON'T PUSH INTO MASTER!

## Commit messages

```
[+] Added * v.0.1.e – Something added
[-] Removed * v.0.1.e – Something removed
[*] Updated * v.0.1.e – Something updated
```

## Bugs and etc.
Report bugs and offers directly in Issues.

## Important from VK
Design – [bup](https://www.figma.com/file/687IPxcFUw0BjZM2txCywU)

Trello – [bup](https://vk.com/away.php?to=https%3A%2F%2Ftrello.com%2Finvite%2Fb%2F0AtfdCL7%2F2def16655bccf8c423c281810dfa2855%2F%25D0%25BC%25D0%25BE%25D0%25BD%25D0%25B8%25D1%2582%25D0%25BE%25D1%2580%25D0%25B8%25D0%25BD%25D0%25B3-20&cc_key=)

GitHub – sent access to everyone and awaiting email from Marina Vladimirovna

GitHub + rules –
[bup](https://github.com/encrypted-fox/students_performance_monitoring/wiki/%D0%9F%D1%80%D0%B0%D0%B2%D0%B8%D0%BB%D0%B0-%D0%B8-%D1%83%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B0)

Backend is hosted [here](https://students-monitor.herokuapp.com/)

# API. User guide

## Installation
1. Install PostgreSQL and create server.
2. Create database.
3. In file settings.py change the following words:

    ```
    # /students_performance_monitoring/settings.py
    ...
    
    # Database
    # https://docs.djangoproject.com/en/2.2/ref/settings/#databases

    DATABASES = {
        'default': {
            ...
            'NAME': 'students_performance_monitoring', # name of your database
            'USER': 'postgres', # database username with priveleges
            'PASSWORD': 'root', # your database password for current user
            'HOST': 'localhost', # your database host
            'PORT': '5433', # your database port
        }
    }
    ```

4. Open terminal in project root and run following commands:

    ```bash
    # /
    
    pipenv shell
    pipenv install
    python manage.py makemigrations
    python manage.py migrate
    python manage.py collectstatic
    python manage.py createsuperuser
    ```

5. Enter any data – it will be used to get access to users and groups modifying.
6. For local run use the following command:

    ```bash
    # /
    python manage.py runserver
    ```
7. Go to page ```/api/v0/admin ``` and perform authorization.
8. Go to page ```/api/v0/auth/o/applications ``` and create a new oauth2 application with the follofing data:

```
Name: app, 
Client ID: FFkBdq6jhLkR8E9fZ2yXT1TWqchqfs0KHvA4QpmZ, 
Client Secret: jVUu2AllmRbYdvSGbPCDKzwfVWzViEUpwcilEuy0eI3wteFM2ol8XLwNA3CQb9E0wW9S1aJ14TKeS5X3xaezRnaIazkOD13gZT0iaBdu9ZBWQ5NRLzNMmHp5fpqN6nr7,
Client Type: Confidential, 
Authorization Type: resource-owner passeord based
```

## API Map
To get access to API map and models in text view, follow the link ```/api/v0/swagger/```, or ```/api/v0/redoc/```

___
MPU 2019 - 2020
