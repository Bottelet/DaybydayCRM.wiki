## Insertion of dummy data

If you want to just play around and test the CRM, you can very easily insert dummy data after completing the installation steps. Simply issue the following command to insert dummy data:
```
php artisan db:seed --class=DummyDatabaseSeeder
```
This will create 5 users, 50 clients, 50 contacts, 130 tasks and 30 leads. You should only perform this step on a brand new installation of Flarepoint, since it assumes certain IDs and such when inserting the dummy data.