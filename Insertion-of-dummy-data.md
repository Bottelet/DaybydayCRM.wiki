##Insertion of dummy data

If you want to just play around and test the CRM, you can very easily insert dummy data after completing the installation steps, follow the commands below.

```
    php artisan db:seed --class=UsersDummyTableSeeder (Creates 5 extra users and are required)
    php artisan db:seed --class=ClientsDummyTableSeeder (Creates 50 new clients)
    php artisan db:seed --class=TasksDummyTableSeeder (Creates 130 tasks, requires clients & users seeding)
    php artisan db:seed --class=LeadsDummyTableSeeder (Creates 30 leads, requires clients & users seeding)
    
```

All of these will fill the database with client, tasks, leads etc, to give a fast example of how the CRM works, it is important, that nothing else is done as some of the data is inserted to work with a specific ID.