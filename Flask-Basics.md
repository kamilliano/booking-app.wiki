## 1. Flask basics - creating/running app
Environment I work on: Python 3.6.2

Prerequisites:
`pip install flask`

Create a new application.py file with following code: 

```
#/usr/bin/python
from flask import Flask

app = Flask(__name__)

@app.route("/")
def index():
    return "Hello"

if __name__ == '__main__':
    app.run()
```

Execute the above app by running the script, by running 

`application.py`

When you navigate to http://127.0.0.1:5000 in your browser, your request should return you string value from index function.

The app decorator maps the GET route to your function.

## 2. Now let's restructure the project so it has the following files/folders:

```
booking-app
│   application.py 
│      
└───bookings
    │   __init__.py
    │   config.py
    │
    └───main
        │   __init__.py
        │   views.py

```
The main module will contain all the routes to the pages that will require authorisation. In the main \_\_init\_\_.py file inserts the below code. Blueprint is kind of application extension that can be registered at configuration. When the project grows more granularity means that you don't end up with gigantic files (also separation of concerns).

```
from flask import Blueprint

main = Blueprint('main', __name__)

from . import views
```
In main view.py file copy the following:

```
from . import main

@main.route("/")
def index():
    return "Hello"
``` 
This is the same route mapping as in (1). Note main is the decorator.

Now we are adding config.py with app-runtime configurations:
```
import os

basedir = os.path.abspath(os.path.dirname(__file__))


class Config:
    SECRET_KEY = "\x94'#\xe8\xdc\xd1I\x8f\x0b+\x053\xd2=Ef\xf4d\xbd&\xcb\xf11\xac"
    DEBUG = False

class DevConfig(Config):
    DEBUG = True
    #MYSQL_DATABASE_URI = 'mysql+mysqldb:///' + os.path.join(basedir, 'bookings-dev.db')
    

class TestConfig(Config):
    TESTING = True
    #MYSQL_DATABASE_URI = 'mysql+mysqldb:///' + os.path.join(basedir, 'bookings-test.db')
    WTF_CSRF_ENABLED = False #unit testing forms

class ProdConfig(Config):
    DEBUG = False
    #MYSQL_DATABASE_URI = 'mysql+mysqldb:///' + os.path.join(basedir, 'bookings-prod.db')

#map keys to config object
config_by_name = dict(
    dev = DevConfig,
    test = TestConfig,
    prod = ProdConfig
)
```

In the bookings __init__.py file, add the following:
```
from flask import Flask

from .config import config_by_name

def create_app(config_name):
    #setup and configuration
    app = Flask(__name__)
    app.config.from_object(config_by_name[config_name])

    from Bookings.main import main as main_blueprint
    app.register_blueprint(main_blueprint, url_prefix='/')

    return app 
```

This script defines the create_app function that binds configurations and blueprints to the app.

Finally, modify the application.py with following code:
```
#/usr/bin/python

from Bookings import create_app
import os

app = create_app(os.getenv('BOOKINGS_ENV') or 'dev')

if __name__ == '__main__':
    app.run()
```  
The script fetches create_app function from bookings module and then passes environment variable or defaults to 'dev'.
Note: at this stage, no DB model is being created - we will come back to it. 

When you run your application.py you should see 'hello' string upon HTTP GET request.

## 3. Serving as a template

Create a templates folder in bookings directory. 

Add 'index_test.html' with following contents:

```
<!DOCTYPE html>
<html lang="en">

    <head>

        <meta charset="utf-8"/>
        <meta content="initial-scale=1, width=device-width" name="viewport"/>
        <title>Booking App</title>

    </head>

    <body>
            <!-- 
                TODO: add navigation 
            -->

        <main>
            <h2>Hello from Booking App</h2>
        </main>  
    </body>
</html>
```
In the main 'views.py' import render_template and update index definition to the following:

`from flask import render_template`

```
def index():
    return render_template("index_test.html")
```

Run the app. You should see now HTML being rendered.

At this stage all I can say this is your basic set up that renders basic static content from a template.

## 4. Adding more markup, javascript/CSS files and more routes

Create a new index.html file and copy contents from index_test.html.

Extract head tag into a new head.html file in layouts folder.

Fill the contents of the head tags with the following code and save.

I added bootstrap CSS/JS from CDNs but if are working offline you might have to download them.

Create `static` folder with `css` and `js` subfolders for your CSS/JS assets. 


```
<head>
    <meta charset="utf-8"/>
    <meta content="initial-scale=1, width=device-width" name="viewport"/>

    <!-- documentation at http://getbootstrap.com/, alternative themes at https://www.bootstrapcdn.com/bootswatch/ -->
    <link href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css" rel="stylesheet"/>
    
    <!-- custom css -->
    <link href="{{ url_for('static', filename='styles.css') }}" rel="stylesheet"/>

    <script src="https://code.jquery.com/jquery-3.1.1.min.js"></script>
    <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/js/bootstrap.min.js"></script>
    
    <!-- datatables -->
    <script type="text/javascript" charset="utf8" src="//cdn.datatables.net/1.10.16/js/jquery.dataTables.js"></script>
    <link rel="stylesheet" type="text/css" href="//cdn.datatables.net/1.10.16/css/jquery.dataTables.css">
    
    <!-- custom js-->
    <script type="text/javascript" href="{{ url_for('static', 'custom.js') }}"></script>
    
    <title>Booking App: {% block title %}{% endblock %}</title>
</head>
```

## 5. Connecting MS-SQL 

TODO

## 6. Adding authorization to selected pages

TODO