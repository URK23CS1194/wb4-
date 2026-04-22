# wb4-
Create a CI pipeline using GitHub Actions to build and push a Docker image of a Python app to Docker Hub


Here is a **clear exam-ready answer with AIM + PROCEDURE + explanation of every step**.
AAAAAAAAAAAANNNNNNNNNNNNNNNNNNSSSSSSSSSSSSSSSS
name: Build and Push Docker Image

on:
  push:
    branches: [ main ]

jobs:
  build-push:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Log in to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}

      - name: Build Docker image
        run: docker build -t ${{ secrets.DOCKER_USERNAME }}/python-app:latest .

      - name: Push to Docker Hub
        run: docker push ${{ secrets.DOCKER_USERNAME }}/python-app:latest







---

# ✅ **AIM**

To create a Continuous Integration (CI) pipeline using **GitHub Actions** that automatically builds a Docker image of a Python application and pushes it to **Docker Hub** whenever code is pushed to the `main` branch.

---

# 🧾 **PROCEDURE**

## 🔹 Step 1: Create Python Application

* Create a simple Python app (example Flask app)
* Save it as `app.py`

```python
from flask import Flask
app = Flask(__name__)

@app.route('/')
def home():
    return "Hello from Docker CI Pipeline"

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```

👉 **Explanation:**

* Imports Flask framework
* Creates a web app
* Displays message on homepage
* Runs on port 5000

---

## 🔹 Step 2: Create Dockerfile

Create a file named `Dockerfile`

```dockerfile
FROM python:3.9

WORKDIR /app

COPY . /app

RUN pip install flask

CMD ["python", "app.py"]
```

👉 **Explanation:**

* `FROM python:3.9` → base image
* `WORKDIR /app` → sets working directory
* `COPY . /app` → copies project files
* `RUN pip install flask` → installs dependency
* `CMD` → runs Python app

---

## 🔹 Step 3: Add Secrets in GitHub

Go to:
👉 **Repo → Settings → Secrets and variables → Actions**

Add:

* `DOCKER_USERNAME` → Docker Hub username
* `DOCKER_PASSWORD` → Docker Hub access token

👉 **Explanation:**

* Secrets protect sensitive login details
* Used in GitHub Actions securely

---

## 🔹 Step 4: Create Workflow File

Create path:

```
.github/workflows/docker-publish.yml
```

---

## 🔹 Step 5: GitHub Actions CI Pipeline

```yaml
name: Build and Push Docker Image

on:
  push:
    branches: [ main ]
```

👉 **Explanation:**

* Workflow name: Build and Push Docker Image
* Trigger: runs when code is pushed to `main`

---

## 🔹 Step 6: Define Job

```yaml
jobs:
  build-push:
    runs-on: ubuntu-latest
```

👉 **Explanation:**

* Job name: build-push
* Runs on GitHub-hosted Linux machine

---

## 🔹 Step 7: Checkout Code

```yaml
steps:
  - name: Checkout code
    uses: actions/checkout@v3
```

👉 **Explanation:**

* Downloads repository code into runner
* Required before building Docker image

---

## 🔹 Step 8: Login to Docker Hub

```yaml
  - name: Log in to Docker Hub
    uses: docker/login-action@v3
    with:
      username: ${{ secrets.DOCKER_USERNAME }}
      password: ${{ secrets.DOCKER_PASSWORD }}
```

👉 **Explanation:**

* Authenticates Docker Hub
* Uses GitHub secrets securely

---

## 🔹 Step 9: Build Docker Image

```yaml
  - name: Build Docker image
    run: docker build -t ${{ secrets.DOCKER_USERNAME }}/python-app:latest .
```

👉 **Explanation:**

* Builds Docker image from Dockerfile
* Tags image as `python-app:latest`

---

## 🔹 Step 10: Push Image to Docker Hub

```yaml
  - name: Push to Docker Hub
    run: docker push ${{ secrets.DOCKER_USERNAME }}/python-app:latest
```

👉 **Explanation:**

* Uploads Docker image to Docker Hub repository
* Makes image available for deployment anywhere

---

# 🚀 **RESULT**

Whenever code is pushed to the `main` branch:

* GitHub Actions automatically triggers
* Docker image is built successfully
* Image is pushed to Docker Hub

---

# 🧠 **CONCLUSION**

This CI pipeline automates:

* Code fetching
* Docker image building
* Secure login
* Image pushing to Docker Hub

👉 This reduces manual work and ensures continuous integration.

---

If you want, I can also give:
✅ Diagram of CI pipeline
✅ Viva questions with answers
✅ 2-mark / 5-mark / 10-mark exam format




