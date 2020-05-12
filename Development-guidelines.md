## Instructions for getting setup 

- Checkout and setup
```
git clone git@github.com:farridav/Django-Poll-App.git
git clone git@github.com:farridav/django-jazzmin.git

cd Django-Poll-App
pipenv install --dev
pip install -e ../django-jazzmin/
```

- Generate some fake data with `python manage.py seeder`
- Create superuser with `python manage.py createsuperuser`
- Runserver `python manage.py runserver_plus` and login at http://localhost:8000/admin
- Tweak `JAZZMIN_SETTINGS` within `Django-Poll-App/pollme/settings.py` as necessary
