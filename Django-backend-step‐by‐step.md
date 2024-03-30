## Create backend project

This command create new Django project "core"
```bash
django-admin startproject core
```

Rename core folder on backend
```bash
mv core backend
```
You must go to the backend folder
```bash
cd backend
```
We create 2 apps
```bash
python manage.py startapp api
```
```bash
python manage.py startapp address_book
```
We must editing the settings.py `backend/core/settings.py` file for connection with database on Supabase and secure our app by using environments variables

Test connection with database
```bash
python manage.py makemigrations
```
Result: _No changes detected_

Apply all changes to database
```bash
python manage.py migrate
```