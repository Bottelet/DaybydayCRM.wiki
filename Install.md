## Installation



**How to**

- Insert project into empty folder / git clone https://github.com/Bottelet/Flarepoint-crm.git
- Create an empty database table
- Copy the .env.example to .env and insert the Database config
- Run the following commands
```
    composer install
    php artisan migrate --seed
    php artisan key:generate
```
- configure your web server according to the web server configuration steps here to get pretty URLs: https://laravel.com/docs/5.8#web-server-configuration
- login in with these credentials  Mail: admin@admin.com Password: admin123 (Can be changed in the dashboard)
- DONE

You can now very easily insert dummy data into the CRM. For more info look at [Insertion of dummy data](https://github.com/Bottelet/Flarepoint-crm/wiki/Insertion-of-dummy-data)
