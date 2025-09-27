# Django Social Media App

A Django-based social media application with features like user authentication, posts, likes, follows, and profile management.

## Features

- User registration and authentication
- Create and view posts with images
- Like/unlike posts
- Follow/unfollow users
- User profiles with bio and location
- Search functionality
- Responsive design

## Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd social_book
```

2. Create a virtual environment:
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

4. Run migrations:
```bash
python manage.py migrate
```

5. Create a superuser:
```bash
python manage.py createsuperuser
```

6. Run the development server:
```bash
python manage.py runserver
```

## Usage

1. Visit `http://127.0.0.1:8000/` in your browser
2. Sign up for a new account or sign in
3. Upload posts, follow users, and interact with the social media platform

## Project Structure

- `core/` - Main Django app containing models, views, and URLs
- `templates/` - HTML templates for the application
- `static/` - Static files (CSS, JS, images)
- `media/` - User uploaded files (profile images, post images)

## Technologies Used

- Django 5.2.5
- Python 3.x
- SQLite database
- HTML/CSS/JavaScript
- Bootstrap for styling

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## License

This project is open source and available under the MIT License.
