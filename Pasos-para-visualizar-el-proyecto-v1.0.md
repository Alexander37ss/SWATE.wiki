# Comandos para descargar y visualizar el proyecto
```
    cd /c/xampp/htdocs/
    git clone https://github.com/Alexander37ss/SWATE.git
    cd SWATE
    git checkout dev
    composer update
```

- Tener xampp versión mayor a 8.1.x [(Instalar en caso de no tenerlo)](https://www.apachefriends.org/es/index.html)
- Tener Node Js [(Instalar en caso de no tenerlo)](https://nodejs.org/en/)
- Copiar .env.example y renombrarlo a .env
- crear bd y nombrarla swate

```
    composer require spatie/laravel-permission
    php artisan optimize:clear

    php artisan migrate --seed

    php artisan key:generate
    npm install
    npm run dev
``` 
## En caso de querer hacer push de una rama especifica
```
    git push origin <nombre-rama>
```

## En caso de querer hacer pull de una rama especifica
```
    git pull origin <nombre-rama>
```