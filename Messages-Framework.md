# 💬 Django Messages Framework – Telling Users What’s Going On

In this tutorial, we will explore the **Messages Framework** in Django, which is an essential tool for providing feedback to users. Whether it’s notifying a user of successful form submissions, login errors, or system messages, the Django **Messages Framework** allows you to display one-time notifications to users.

---

## 🗂️ Step 1: Introduction to the Messages Framework

The **Messages Framework** allows Django to send short messages to users that are displayed on the next page they visit. These messages can be used for various purposes:
- Informing users of successful operations (e.g., account creation, form submission).
- Warning users about potential issues (e.g., login failures, incomplete forms).
- Displaying error messages (e.g., invalid data input).

Messages are stored in the session and are displayed only once, then automatically removed.

---

## 🧩 Step 2: Setting Up the Messages Framework

Django has built-in support for messages, but to use it, you need to ensure that certain settings are in place.

### 🖼️ Step 2.1: Ensure Middleware is Configured

The Messages Framework requires that the **`MessageMiddleware`** be included in the `MIDDLEWARE` setting in `settings.py`:

```python
# settings.py
MIDDLEWARE = [
    'django.middleware.security.SecurityMiddleware',
    'django.contrib.sessions.middleware.SessionMiddleware',
    'django.contrib.messages.middleware.MessageMiddleware',  # This line is crucial
    'django.middleware.common.CommonMiddleware',
    # Other middleware...
]
```

This middleware handles storing messages in the session.

---

## 🧩 Step 3: Displaying Messages in Views

You can add messages in your views to inform users of various events, such as a successful form submission or an error during processing.

### 🖼️ Example: Adding a Message

Django has multiple types of messages:
- **`messages.success()`** – For successful operations.
- **`messages.warning()`** – For warnings or notices.
- **`messages.error()`** – For errors or failure notifications.
- **`messages.info()`** – For informational messages.

Here’s how you can add a message in your views:

```python
# views.py
from django.shortcuts import render
from django.contrib import messages

def my_view(request):
    # Add a success message
    messages.success(request, 'Your changes have been saved successfully!')
    
    # Add a warning message
    messages.warning(request, 'Make sure to check your email for verification.')

    return render(request, 'my_template.html')
```

In this example, we add both a **success** and a **warning** message.

---

## 🧩 Step 4: Displaying Messages in Templates

Once the messages are added in the view, you need to display them on the page using a template. Django provides a simple way to loop through and display all messages that have been added to the context.

### 🖼️ Step 4.1: Show Messages in the Template

You can display messages using the `{% for %}` tag in your templates. Here’s an example of how to display messages in `my_template.html`:

```html
<!-- my_template.html -->
{% if messages %}
  <ul class="messages">
    {% for message in messages %}
      <li class="message {{ message.tags }}">{{ message }}</li>
    {% endfor %}
  </ul>
{% endif %}
```

In this code:
- We check if there are any messages using `{% if messages %}`.
- If there are messages, we loop through them and display each one as a list item (`<li>`).
- The `{{ message.tags }}` part is used to apply CSS classes based on the message type (success, error, warning, etc.).

### 🖼️ Step 4.2: Styling the Messages

You can use the `{{ message.tags }}` to apply different CSS classes for different types of messages. For example:

```css
/* styles.css */
.messages {
    list-style-type: none;
    padding: 0;
}

.messages .success {
    color: green;
    background-color: lightgreen;
    padding: 10px;
    border: 1px solid green;
}

.messages .warning {
    color: orange;
    background-color: lightyellow;
    padding: 10px;
    border: 1px solid orange;
}

.messages .error {
    color: red;
    background-color: lightcoral;
    padding: 10px;
    border: 1px solid red;
}

.messages .info {
    color: blue;
    background-color: lightblue;
    padding: 10px;
    border: 1px solid blue;
}
```

This CSS will style the messages differently based on their type.

---

## 🧩 Step 5: Advanced Usage – Adding Custom Message Tags

You can also add custom message tags if you need more control over the styling of different messages.

### 🖼️ Example: Custom Message Tags

If you want to add a custom message type, you can provide your own tag when adding a message.

```python
# views.py
from django.shortcuts import render
from django.contrib import messages

def custom_message_view(request):
    messages.add_message(request, messages.INFO, 'This is a custom message', extra_tags='custom-tag')
    return render(request, 'custom_template.html')
```

In the template, you can access the custom tag:

```html
<!-- custom_template.html -->
{% if messages %}
  <ul class="messages">
    {% for message in messages %}
      <li class="message {{ message.tags }}">{{ message }}</li>
    {% endfor %}
  </ul>
{% endif %}
```

And in your CSS:

```css
.messages .custom-tag {
    color: purple;
    background-color: lavender;
    padding: 10px;
    border: 1px solid purple;
}
```

---

## 🧩 Step 6: Using Flash Messages for One-Time Notifications

Django’s **Messages Framework** is built on the concept of **flash messages**, which are temporary messages displayed only once. Flash messages are often used to notify users of actions such as form submission success, login status, etc.

### 🖼️ Example: Flash Messages

In the view, you can add a flash message:

```python
# views.py
from django.contrib import messages
from django.shortcuts import render

def flash_message_view(request):
    messages.info(request, "Your password has been updated successfully!")
    return render(request, 'flash_message_template.html')
```

In the template, you can display the message:

```html
<!-- flash_message_template.html -->
{% if messages %}
  <div class="alert">
    {% for message in messages %}
      <p>{{ message }}</p>
    {% endfor %}
  </div>
{% endif %}
```

---

## 🧩 Step 7: Example of Using Messages Framework with Forms

One common use of messages is when a form is successfully submitted or contains errors. Here’s how you might use the Messages Framework with a Django form.

### 🖼️ Example: Handling Form Submissions

Let’s say you have a simple form where users can update their profile.

```python
# forms.py
from django import forms

class ProfileForm(forms.Form):
    username = forms.CharField(max_length=100)
    email = forms.EmailField()
```

In your view, handle the form submission and provide feedback:

```python
# views.py
from django.shortcuts import render, redirect
from django.contrib import messages
from .forms import ProfileForm

def update_profile(request):
    if request.method == 'POST':
        form = ProfileForm(request.POST)
        if form.is_valid():
            # Process form data (e.g., update profile)
            messages.success(request, 'Your profile has been updated successfully!')
            return redirect('profile')
        else:
            messages.error(request, 'There was an error with your submission. Please try again.')
    else:
        form = ProfileForm()

    return render(request, 'update_profile.html', {'form': form})
```

### 🖼️ Displaying Form Messages

In your `update_profile.html` template, display the messages:

```html
<!-- update_profile.html -->
{% if messages %}
  <ul class="messages">
    {% for message in messages %}
      <li class="message {{ message.tags }}">{{ message }}</li>
    {% endfor %}
  </ul>
{% endif %}

<form method="POST">
  {% csrf_token %}
  {{ form.as_p }}
  <button type="submit">Update Profile</button>
</form>
```

---

## 📝 Summary

| **Step**                            | **What Happens**                                                                 |
|-------------------------------------|-----------------------------------------------------------------------------------|
| **1. Introduction to Messages**     | Learn about the Django Messages Framework for user notifications.                |
| **2. Setting Up Messages Framework** | Ensure middleware and settings are configured correctly.                         |
| **3. Displaying Messages in Views** | Add messages to views with `messages.success()`, `messages.error()`, etc.        |
| **4. Displaying Messages in Templates**| Use `{% for message in messages %}` to display messages in your templates.      |
| **5. Customizing Message Tags**     | Apply custom CSS tags for custom message types.                                  |
| **6. Flash Messages**               | Use the Messages Framework to display one-time notifications.                    |
| **7. Using Messages with Forms**    | Provide feedback when processing forms using the Messages Framework.             |

---

