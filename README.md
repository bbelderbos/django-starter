# Django Starter - Build a Blog App

A hands-on exercise to build a simple blog app with Django. You'll create a project from scratch with full CRUD (Create, Read, Update, Delete) functionality.

Follow along with the [PDM 15-minute Django Starter training](https://pybites.circle.so/c/pybites-developer-mindset-pdm-program/sections/117348/lessons/394223). The completed solution is on the `solution` branch.

## Setup

```bash
git clone https://github.com/pybites/django-starter.git
cd django-starter
uv sync
```

Set the required environment variable:

```bash
export SECRET_KEY='some-secret-key'
export DEBUG=True
```

## Steps

### 1. Create the Django project and app

```bash
# I prefer the trailing dot here to avoid nesting the project in another directory
uv run django-admin startproject mysite .
uv run python manage.py startapp blog
```

This gives you the `mysite/` project directory (settings, urls, wsgi) and a `blog/` app directory.

### 2. Configure settings

In `mysite/settings.py`:

- Read `SECRET_KEY` from the environment: `os.environ['SECRET_KEY']`
- Add `'blog'` to `INSTALLED_APPS`
- Set `TEMPLATES` `DIRS` to `[os.path.join(BASE_DIR, 'mysite/templates')]`

### 3. Define the Blog model

In `blog/models.py`, create a `Blog` model with these fields:

- `title` — `CharField(max_length=100)`
- `post` — `TextField`
- `slug` — `SlugField(max_length=50)`
- `cover` — `URLField(blank=True, null=True)`
- `added` — `DateTimeField(auto_now_add=True)`
- `edited` — `DateTimeField(auto_now=True)`

Add a `__str__` method returning the slug and a `Meta` class with `ordering = ['-added']`.

Then run migrations:

```bash
uv run python manage.py makemigrations
uv run python manage.py migrate
```

### 4. Register the model in admin

In `blog/admin.py`:

```python
from django.contrib import admin
from . import models

admin.site.register(models.Blog)
```

Create a superuser to access the admin:

```bash
uv run python manage.py createsuperuser
```

### 5. Create a ModelForm

In `blog/forms.py`, create a `BlogForm` using `ModelForm` with `model = Blog` and `fields = ['title', 'post', 'slug', 'cover']`.

### 6. Write the views

In `blog/views.py`, create these function-based views:

- **`blog_list`** — fetch all posts, render `blog/list.html`
- **`blog_detail`** — fetch a single post by `pk`, render `blog/detail.html`
- **`blog_new`** — handle the form for creating a post
- **`blog_edit`** — handle the form for editing an existing post
- **`blog_delete`** — confirm and delete a post

Use `get_object_or_404`, `redirect`, and `django.contrib.messages` for feedback.

### 7. Set up URL routing

In `blog/urls.py`, define an `app_name = 'blog'` and these patterns:

| URL | View | Name |
|-----|------|------|
| `''` | `blog_list` | `blog_list` |
| `'<int:pk>'` | `blog_detail` | `blog_detail` |
| `'new'` | `blog_new` | `blog_new` |
| `'edit/<int:pk>'` | `blog_edit` | `blog_edit` |
| `'delete/<int:pk>'` | `blog_delete` | `blog_delete` |

In `mysite/urls.py`, include the blog URLs at the root and the admin at `'my-backend/'`:

```python
from django.contrib import admin
from django.urls import include, path

urlpatterns = [
    path('', include('blog.urls')),
    path('my-backend/', admin.site.urls),
]
```

### 8. Create the templates

Create a base template at `mysite/templates/base.html` with a `{% block content %}` block.

Then create these templates in `blog/templates/blog/`:

- **`list.html`** — table of posts with links to detail, edit, and delete
- **`detail.html`** — show a single post with an edit link
- **`form.html`** — reusable form template for both new and edit
- **`delete.html`** — confirmation page with a POST form

### 9. Run the app

```bash
uv run python manage.py runserver
```

Visit http://127.0.0.1:8000 to see your blog and http://127.0.0.1:8000/my-backend/ for the admin.

## Check the solution

Compare your work against [the solution branch](https://github.com/bbelderbos/django-starter/tree/solution).

## Resources

- [Models](https://docs.djangoproject.com/en/stable/topics/db/models/)
- [ModelForm](https://docs.djangoproject.com/en/stable/topics/forms/modelforms/)
- [Views](https://docs.djangoproject.com/en/stable/topics/http/views/)
- [URL dispatcher](https://docs.djangoproject.com/en/stable/topics/http/urls/)
- [Templates](https://docs.djangoproject.com/en/stable/topics/templates/)
- [Pybites YouTube Django playlist](https://www.youtube.com/playlist?list=PLhaG3iqe9VDYVynAZCY1THIoH1cacJG1s)
- Antonio Melé's [Django 5 by Example book](https://www.amazon.com/dp/1805125451) and [Top 10 Django Plugin Recommendations podcast episode](https://www.youtube.com/watch?v=IVLQlD-Vveo)
