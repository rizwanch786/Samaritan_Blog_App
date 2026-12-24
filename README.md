# Samaritan Blog App

Django blog application with admin customization and email password reset.

## Setup

1. Create a virtual environment:

```bash
virtualenv envs
```

2. Activate the virtual environment:

```bash
source envs/bin/activate
```

3. Install dependencies:

```bash
pip install -r requirements.txt
```

4. Apply migrations and create a local superuser:

```bash
python manage.py migrate
python manage.py createsuperuser
```

5. Start the development server:

```bash
python manage.py runserver
```

Use your own local credentials. Do not commit passwords or other secrets to this repository.
