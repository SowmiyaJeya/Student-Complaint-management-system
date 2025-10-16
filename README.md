# Student Complaint Management System

A Django-based web application for managing student complaints in an educational institution. Students can register, login, and submit complaints, while administrators can review and take actions on them.

## Features

- **Student Registration and Login**: Secure user authentication for students
- **Complaint Submission**: Students can file complaints with categories and descriptions
- **Admin Dashboard**: Administrators can view all complaints, track status, and manage actions
- **Email Notifications**: Automatic email notifications to admins for new complaints and to students for action updates
- **Complaint Tracking**: Students can view their submitted complaints and their status
- **Action Management**: Admins can record actions taken on complaints

## Technologies Used

- **Backend**: Django 4.2.1
- **Database**: SQLite (default, can be changed to PostgreSQL/MySQL for production)
- **Email**: SMTP (configured for Gmail)
- **Frontend**: HTML, CSS, JavaScript (Django templates)
- **Environment Management**: python-dotenv

## Installation and Setup

### Prerequisites

- Python 3.9 or higher
- Virtual environment (recommended)

### Steps

1. **Clone or Download the Project**
   ```
   cd path/to/your/projects
   # Assuming you have the project in the current directory
   ```

2. **Create and Activate Virtual Environment**
   ```bash
   python -m venv venv
   # On Windows:
   venv\Scripts\activate
   # On macOS/Linux:
   source venv/bin/activate
   ```

3. **Install Dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Environment Variables**
   - Copy the `.env` file (it's already created with your current settings)
   - For security, ensure sensitive information is properly set:
     - `SECRET_KEY`: Django secret key
     - `EMAIL_HOST_USER`: Your Gmail address
     - `EMAIL_HOST_PASSWORD`: Your Gmail app password

   **Note**: Never commit the `.env` file to version control. It's already added to `.gitignore`.

5. **Database Setup**
   ```bash
   python manage.py migrate
   ```

6. **Create Superuser (Optional, for Django admin)**
   ```bash
   python manage.py createsuperuser
   ```

7. **Run the Development Server**
   ```bash
   python manage.py runserver
   ```

   Access the application at `http://127.0.0.1:8000/`

## Usage

### For Students

1. **Register**: Create an account with username, mobile number, email, and password
2. **Login**: Use your credentials to log in
3. **Submit Complaint**: Fill in the complaint form with category and description
4. **View Complaints**: Check the status of your submitted complaints
5. **View Details**: See actions taken on resolved complaints

### For Administrators

1. **Admin Login**: Use admin credentials (configured in the database)
2. **Dashboard**: View all complaints, pending counts, and resolved counts
3. **Take Action**: Review complaints and record actions taken
4. **Email Notifications**: Automatic emails are sent for new complaints and actions

## Project Structure

```
STUDENT COMPAINT MANAGEMENT SYSTEM/
├── djangoProject/          # Main Django project settings
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── app/                    # Main application
│   ├── models.py          # Database models
│   ├── views.py           # Business logic
│   ├── urls.py            # App-specific URLs
│   ├── templates/         # HTML templates
│   └── static/            # CSS, JS, images
├── venv/                  # Virtual environment (ignored)
├── db.sqlite3             # Database (ignored)
├── .env                   # Environment variables (ignored)
├── .gitignore             # Git ignore rules
├── requirements.txt       # Python dependencies
└── README.md              # This file
```

## Models

- **Register**: Student user information
- **pcm**: Complaint details (name, category, description, date, status)
- **adminl**: Admin login credentials
- **Actiontake**: Records of actions taken on complaints

## Security Notes

- Sensitive information (SECRET_KEY, email credentials) are stored in environment variables
- Passwords are stored in plain text in the database (not recommended for production - use Django's auth system instead)
- DEBUG is set to True for development - change to False in production
- ALLOWED_HOSTS is empty - configure for production deployment

## Production Deployment

For production deployment:

1. Set `DEBUG = False`
2. Configure `ALLOWED_HOSTS`
3. Use a production database (PostgreSQL recommended)
4. Set a secure `SECRET_KEY`
5. Use environment variables for all sensitive data
6. Configure proper email settings
7. Use a WSGI server like Gunicorn
8. Set up static file serving

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is for educational purposes. Please ensure compliance with your institution's policies.