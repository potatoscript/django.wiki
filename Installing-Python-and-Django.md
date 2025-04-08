## 🧰 What You Need Before Starting

| 📦 Tool | ✅ Required |
|--------|-------------|
| 🐍 Python 3 | Yes! |
| 💻 A Terminal (Command Prompt / Terminal app) | Yes! |
| 🧠 Curiosity & patience | Absolutely yes! |

---

## 🌐 Step 1: Install Python (for Windows, macOS, Linux)

### 🔹 For Windows

1. 👉 Go to [https://www.python.org/downloads/](https://www.python.org/downloads/)  
2. Click the big **yellow button** that says `Download Python 3.x.x`  
3. **VERY IMPORTANT**: ✅ Check the box **“Add Python to PATH”** before clicking **Install Now**  
   ![Add Python to PATH](https://i.imgur.com/3x3Z7BP.png)

4. Wait until it finishes. Then open **Command Prompt (CMD)** and type:

```bash
python --version
```

✅ You should see something like:

```
Python 3.12.1
```

🎉 You did it!

---

### 🍎 For macOS

1. macOS often comes with Python installed, but it’s usually **Python 2**.
2. So, open Terminal and install Homebrew (if you don’t have it):

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

3. Then install Python:

```bash
brew install python
```

4. Check the version:

```bash
python3 --version
```

🎉 Done!

---

### 🐧 For Linux (Ubuntu/Debian)

Open your Terminal and run:

```bash
sudo apt update
sudo apt install python3 python3-pip
```

Check:

```bash
python3 --version
```

🎉 Ready to roll!

---

## 🧪 Step 2: Create a Virtual Environment

> A **virtual environment** is like a sandbox just for your project.  
> It keeps your project clean and tidy 🧼

1. In your Terminal, make a new folder:

```bash
mkdir django_app
cd django_app
```

2. Create the virtual environment:

```bash
python -m venv env
```

3. Activate the virtual environment:

- 🪟 Windows:

```bash
env\Scripts\activate
```

- 🍏 Mac/Linux:

```bash
source env/bin/activate
```

✨ If it works, your terminal prompt will show:

```
(env) your-folder-name $
```

💡 Don’t forget to activate your environment **every time** before coding Django.

---

## 📦 Step 3: Install Django

While inside your virtual environment, run:

```bash
pip install django
```

✅ To confirm Django installed:

```bash
django-admin --version
```

Output:

```
5.0.3
```

🎉 You just installed Django!

---

## 🎁 Bonus: Freeze Your Requirements (Optional but Professional)

Let’s record the installed packages so others can copy your setup:

```bash
pip freeze > requirements.txt
```

Later, you (or your team) can run:

```bash
pip install -r requirements.txt
```

🔥 Very pro move!

---
