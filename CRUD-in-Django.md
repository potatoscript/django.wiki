# 🍩 CRUD Operations – Create, Read, Update, Delete

> **CRUD** means:
- 🆕 **Create** something new
- 👀 **Read** and show data
- ✏️ **Update** what’s already there
- ❌ **Delete** stuff when you don’t need it

With Django, this is actually fun to build! Let's create a small blog-like app to understand everything 🌱

---

## 🔧 Step 1: Setup – Let's Create a Model

In `models.py`, we make a model called `Post`.

```python
from django.db import models

class Post(models.Model):
    title = models.CharField(max_length=100)
    content = models.TextField()
    created = models.DateTimeField(auto_now_add=True)

    def __str__(self):
        return self.title
```

---

## 🗂️ Step 2: Make Migrations & Migrate

```bash
python manage.py makemigrations
python manage.py migrate
```

Now Django creates a database table for `Post` ✅

---

## ✨ Step 3: Create Sample Data (Optional)

In the Django admin panel or shell:

```bash
python manage.py shell
```

```python
from yourapp.models import Post
Post.objects.create(title='My First Post', content='Hello Django!')
```

---

# 🎯 CRUD Operations in Django Using CBVs (Class-Based Views)

---

## 🆕 C = **Create** a New Post

### 👩‍🏫 View (in `views.py`)

```python
from django.views.generic.edit import CreateView
from django.urls import reverse_lazy
from .models import Post

class PostCreateView(CreateView):
    model = Post
    fields = ['title', 'content']
    template_name = 'post_form.html'
    success_url = reverse_lazy('post-list')
```

### 🌐 URL (in `urls.py`)

```python
path('post/new/', PostCreateView.as_view(), name='post-create'),
```

### 📄 Template (`post_form.html`)

```html
<h1>🆕 Create New Post</h1>
<form method="post">
    {% csrf_token %}
    {{ form.as_p }}
    <button type="submit">Create</button>
</form>
```

---

## 👀 R = **Read** (View All Posts or One Post)

### 📋 List View – Show All Posts

```python
from django.views.generic import ListView

class PostListView(ListView):
    model = Post
    template_name = 'post_list.html'
    context_object_name = 'posts'
```

```python
path('', PostListView.as_view(), name='post-list'),
```

📝 `post_list.html`

```html
<h1>📃 All Posts</h1>
<ul>
  {% for post in posts %}
    <li>
      <a href="{% url 'post-detail' post.pk %}">{{ post.title }}</a>
    </li>
  {% endfor %}
</ul>
<a href="{% url 'post-create' %}">➕ Add New Post</a>
```

### 🔎 Detail View – Show One Post

```python
from django.views.generic import DetailView

class PostDetailView(DetailView):
    model = Post
    template_name = 'post_detail.html'
```

```python
path('post/<int:pk>/', PostDetailView.as_view(), name='post-detail'),
```

📝 `post_detail.html`

```html
<h2>{{ object.title }}</h2>
<p>{{ object.content }}</p>
<p><a href="{% url 'post-update' object.pk %}">✏️ Edit</a></p>
<p><a href="{% url 'post-delete' object.pk %}">❌ Delete</a></p>
```

---

## ✏️ U = **Update** a Post

```python
from django.views.generic.edit import UpdateView

class PostUpdateView(UpdateView):
    model = Post
    fields = ['title', 'content']
    template_name = 'post_form.html'
    success_url = reverse_lazy('post-list')
```

```python
path('post/<int:pk>/edit/', PostUpdateView.as_view(), name='post-update'),
```

✅ We reuse the same `post_form.html` template!

---

## ❌ D = **Delete** a Post

```python
from django.views.generic.edit import DeleteView

class PostDeleteView(DeleteView):
    model = Post
    template_name = 'post_confirm_delete.html'
    success_url = reverse_lazy('post-list')
```

```python
path('post/<int:pk>/delete/', PostDeleteView.as_view(), name='post-delete'),
```

📝 `post_confirm_delete.html`

```html
<h2>🗑️ Are you sure you want to delete "{{ object.title }}"?</h2>
<form method="post">
    {% csrf_token %}
    <button type="submit">Yes, delete</button>
    <a href="{% url 'post-list' %}">Cancel</a>
</form>
```

---

# 🧠 Full CRUD Flow Summary

| Action | URL | View | Template |
|-------|-----|------|----------|
| Create | `/post/new/` | `PostCreateView` | `post_form.html` |
| Read All | `/` | `PostListView` | `post_list.html` |
| Read One | `/post/1/` | `PostDetailView` | `post_detail.html` |
| Update | `/post/1/edit/` | `PostUpdateView` | `post_form.html` |
| Delete | `/post/1/delete/` | `PostDeleteView` | `post_confirm_delete.html` |

---

## 🛠 Tips

- 🔐 Use `LoginRequiredMixin` if users must log in
- 🎨 Style with Bootstrap or Tailwind CSS
- 🧪 Test with `python manage.py runserver`

---

