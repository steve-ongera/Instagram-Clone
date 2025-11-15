# Instagram Clone

A full-featured Instagram clone built with Django, featuring user authentication, image uploads, likes, comments, and real-time social interactions.

##  Table of Contents

- [Features](#features)
- [Technologies Used](#technologies-used)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [Screenshots](#screenshots)
- [Contact](#contact)
- [License](#license)

##  Features

- 🔐 User authentication (registration, login, logout)
- 📸 Image upload and sharing
- ❤️ Like and unlike posts
- 💬 Comment on posts
- 👤 User profiles
- 👥 Follow/unfollow users
- 🔍 Explore feed
- 📱 Responsive design

##  Technologies Used

- **Backend:** Django (Python)
- **Frontend:** HTML, CSS, JavaScript
- **Database:** SQLite (development) / PostgreSQL (production)
- **Authentication:** Django Authentication System
- **Media Storage:** Django File Storage

##  Installation

### Prerequisites

- Python 3.8 or higher
- pip (Python package manager)
- Git

### Setup Steps

1. **Clone the repository**

```bash
git clone https://github.com/RaphaelApeh/instagram-clone.git
cd instagram-clone
```

2. **Create a virtual environment** (recommended)

```bash
python -m venv venv

# On Windows
venv\Scripts\activate

# On macOS/Linux
source venv/bin/activate
```

3. **Install dependencies**

```bash
pip install -r requirements.txt
```

## ⚙️ Configuration

1. **Create environment file**

Create a `.env` file in the root directory and add the following:

```python
DJANGO_SECRET_KEY="your-secret-key-here"
DJANGO_DEBUG=True
```

> **Note:** Generate a secure secret key using Django's `get_random_secret_key()` function or an online generator. Never commit your `.env` file to version control.

2. **Navigate to source directory**

```bash
cd src/
```

3. **Run migrations**

```bash
python manage.py migrate
```

4. **Create a superuser** (optional)

```bash
python manage.py createsuperuser
```

##  Usage

1. **Start the development server**

```bash
python manage.py runserver
```

2. **Access the application**

Open your web browser and navigate to:
```
http://127.0.0.1:8000/
```

3. **Admin panel** (if superuser created)
```
http://127.0.0.1:8000/admin/
```

##  Screenshots

### Login Page
![Login Page](./Instagram.png)

### Main Feed
![Main Feed](./InstagramClone.png)

## 🤝 Contributing
Contributions, issues, and feature requests are welcome! Feel free to check the [issues page](https://github.com/RaphaelApeh/instagram-clone/issues).

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📧 Contact

**Steve Ongera**

-  Phone: [0112284093](tel:+254112284093)
-  Email: [steveongera001@gmail.com](mailto:steveongera001@gmail.com)
-  GitHub: [@SteveOngera](https://github.com/SteveOngera)

##  License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

##  Acknowledgments

- Original project by [Steve Ongera](https://github.com/steve-ongera)
- Django Documentation
- Instagram for design inspiration

---

<div align="center">
  <p>Made with Love  by Steve Ongera</p>
  <p> Star this repository if you found it helpful!</p>
</div>