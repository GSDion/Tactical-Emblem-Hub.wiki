## Project Tree
An overview of what each file and directory is responsible for:
- **`run.py`**: Entry point for running the Flask app.
- **`app/__init__.py`**: Initializes the Flask app and extensions, such as SQLAlchemy and CSRFProtect.
- **`app/models.py`**: Defines the database models using SQLAlchemy.
- **`app/routes.py`**: Contains the route definitions and view functions for handling HTTP requests.
- **`app/forms.py`**: Defines the form classes using Flask-WTF.
- **`app/templates/`**: Contains the HTML templates for rendering the frontend views.
- **`app/static/`**: Contains static assets like CSS stylesheets, JavaScript files, and images.
- **`app/migrations/`**: Stores database migration files (Flask-Migrate).
- **`config.py`**: Contains configuration settings for the Flask app, such as database URI and secret keys.
- **`requirements.txt`**: Lists the Python dependencies required for the project.
- **`db.sqlite`**: The SQLite database file where the application's data is stored 
	- For the development environment, SQLite will be used. In case of production env, Postgresql will be used.
    
To summarize:
- The `run.py` file is placed in the root directory of the project and is used to run the Flask application. 
	- To run app in local env: `python run.py`
- The `app/__init__.py` file is where I initialize and configure the Flask app and its extensions.
- Might need to add folders for proper and concise organization