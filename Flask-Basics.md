## 1. Flask basics - creating/running app
Environment I work on: Python 3.6.2

In your virtualenv:
Prerequisites:
`pip install flask`

Create a new application.py file with following code: 

```python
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
The main module will contain all the routes to the pages that will require content authorisation. In the main \_\_init\_\_.py file inserts the below code. Blueprint is kind of application extension that can be registered at configuration. When the project grows more, granularity means that you don't end up with gigantic files (also the separation of concerns).

```python
from flask import Blueprint

main = Blueprint('main', __name__)

from . import views
```
copy the following to the main view.py file:

```python
from . import main

@main.route("/")
def index():
    return "Hello"
``` 
This is the same route mapping as in step (1). Note the main obj is the decorator now.

Now we are adding config.py with app-runtime configurations:
```python
import os

basedir = os.path.abspath(os.path.dirname(__file__))

class Config:
    #secret key for session signing, use following to generate new 
    # >>> import os
    # >>> os.urandom(24)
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
Explanation: Configuration for different types of application instance. At this stage, we are not using sql, so connection strings are commented out. Debug tells Werkzeug used by Flask to log debugging information during application runtime in dev environment.

In the bookings __init__.py file, add the following:

```python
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

```python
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

```html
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

```python
def index():
    return render_template("index_test.html")
```

Run the app. You should see now HTML being rendered.

At this stage all I can say this is your basic set up that renders basic static content from a template.

## 4. Adding more markup, javascript/CSS files

In bookings directory, create `static` folder with `css` and `js` subfolders for your CSS/JS assets. Add blank `custom.css` and `custom.js` files in these subfolders.

Create a new layout.html file and copy contents from index_test.html.

Extract head tag into a head.html file in layouts folder.

Fill the contents of the head tags with the following code and save.

```html
<head>
    <meta charset="utf-8"/>
    <meta content="initial-scale=1, width=device-width" name="viewport"/>

    <!-- documentation at http://getbootstrap.com/, alternative themes at https://www.bootstrapcdn.com/bootswatch/ -->
    <link href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css" rel="stylesheet"/>
    
    <!-- custom css -->
    <link href="{{ url_for('static', filename='css/custom.css') }}" rel="stylesheet"/>

    <script src="https://code.jquery.com/jquery-3.1.1.min.js"></script>
    <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/js/bootstrap.min.js"></script>
    
    <!-- datatables -->
    <script type="text/javascript" charset="utf8" src="//cdn.datatables.net/1.10.16/js/jquery.dataTables.js"></script>
    <link rel="stylesheet" type="text/css" href="//cdn.datatables.net/1.10.16/css/jquery.dataTables.css">
    
    <!-- custom js-->
    <script type="text/javascript" href="{{ url_for('static', filename='js/custom.js') }}"></script>
    
    <title>Booking App: {% block title %}{% endblock %}</title>
</head>
```

Explanation: I added bootstrap,jquery datatables CSS/JS from CDNs but if are working offline you might have to download them and place them in static folder. The url_for is a function that will be imported from flask module. It searches for contents of the static folder for custom.* files. 

Modify your layouts.html to:

```html
<!DOCTYPE html>
<html lang="en">

   {% include 'head.html' %}

    <body>
            <!-- 
                TODO: add navigation 
            -->

        <main>
            {% block main %}{% endblock %}
        </main>  
    </body>
</html>
```
The `{% %}` tags will tell Jinja2 engine to render the content upon request.

Now create an index.html file with following content:

```html
{% extends "layout.html" %}

{% block title %}
    Home
{% endblock %}

{% block main %}
<h2>Hello From Booking App</h2>
{% endblock main %}
```
Explanation: this page uses layout.html as its base. 
The block contents in the layout with the filled with content from index upon request. 

The last step is to add url_for to the list of flask imports. Views in main folder should appear as:

```python
from flask import render_template, url_for
from . import main

@main.route("/")
def index():
    return render_template("index.html")
```
Run your application and you should see the contents of index rendered in your browser. __tip__ While browsing, press F12 to spot any errors.

Now, let's add navigation in header.html. Add the following code:

```html
<div class="container">
    <nav class="navbar navbar-default">
        <div class="container-fluid">
            <div class="navbar-header">
                <button aria-expanded="false" class="navbar-toggle collapsed" data-target="#navbar" data-toggle="collapse" type="button">
                    <span class="sr-only">Toggle navigation</span>
                    <span class="icon-bar"></span>
                    <span class="icon-bar"></span>
                    <span class="icon-bar"></span>
                </button>
                <a class="navbar-brand" href="{{ url_for('main.index') }}">Acme Booking</span></a>
            </div>
            <div class="collapse navbar-collapse" id="navbar">
                 {% if session.user_id %}
                    <ul class="nav navbar-nav">
                        <li><a href="#">Book an Event</a></li>
                        <li><a href="#">History</a></li>
                        <li><a href="#">My Messages</a></li>
                        
                    </ul>
                    <ul class="nav navbar-nav navbar-right">
                            <li><a href="#">Submit an Issue</a></li>
                        <li><a href="#">Log Out</a></li>
                    </ul>
                {% else %}
                    <ul class="nav navbar-nav navbar-right">
                        <li><a href="#">Submit an Issue</a></li>
                    </ul>
                {% endif %} 
            </div>
        </div>
    </nav>
    {% if get_flashed_messages() %}
        <header>
            <div class="alert alert-info" role="alert">
                {{ get_flashed_messages() | join(" ") }}
            </div>
        </header>
    {% endif %}
</div>
```
Explanation: This is fairly simple navigation Bootstrap menu that you can get from w3school. Extra bits are 
1. `{{ url_for('main.index') }}` - note that in this case we telling the url_for look for our index function in main module.
2. `{% if session.user_id %}` - if else blocks to display appropriate navigation depending if user_id is defined - we will come back to this later when we implement logic for the routes and add authentification and user authorisation to certain routes.

To fake user_id and to test our layout we can import session from flask and set it in the index route as follows:

```python
from flask import render_template, session, url_for, flash
from . import main


@main.route("/")
def index():
    session['user_id'] = 1
    return render_template("index.html")
```  

Run the application and note if you have no errors, comment out session['user_id'] line above and test.

CHECKPOINT. You should have following file structure:

```
booking-app
│   application.py 
│      
└───bookings
    │   __init__.py
    │   config.py
    │
    └───main
    |   │   __init__.py
    |   │   views.py
    |
    |__static
    |   |
    |   |___js 
    |   |   |  custom.js
    |   |   
    |   |___css
    |       |  custom.css
    |
    |__layouts
            | index.html
            | layout.html
            | head.html
            | header.html
```

Run your app to see if everything is running okay. 

## 5. Add logging/registration form objects and pages

Install Flask-WTF extension in your virtualenv

`pip install Flask-WTF`

Create a folder `auth` in `Bookings` module and create a file `forms.py`. Insert the contents:

```Python
from flask_wtf import FlaskForm
from wtforms.fields import StringField, PasswordField, BooleanField, SubmitField

from wtforms.validators import DataRequired, Length, Email, Regexp, EqualTo

class LoginForm(FlaskForm):
    username = StringField("Your Username: ", validators=[DataRequired()])
    password = PasswordField("Password", validators=[DataRequired()])
    remember_me = BooleanField('Stay logged in') #sets a cookie
    submit = SubmitField('Log me in')  

class SignupForm(FlaskForm):
    username = StringField('Username',
                            validators=[
                                DataRequired(), Length(4, 80),
                                Regexp('^[A-Za-z0-9_]{3,}$',
                                    message="Usernames consist of numbers, letters, "
                                    "and underscores.")])
    
    password = PasswordField('Password',
                            validators=[DataRequired(),
                            EqualTo('password2', message='Passwords must match.')])
    
    password2 = PasswordField('Confirm password', validators=[DataRequired()])
    
    email = StringField('Email', 
                        validators=[DataRequired(), Length(1, 120), Email()])
    
    #TODO query database to validate if username OR email if already there
```
Explanaition: 


In `auth` folder create `views.py` file and add following contents:

```python

from . import auth

from flask import render_template, flash, redirect, url_for, request
from flask_login import login_user, logout_user, login_required

from .forms import LoginForm, SignupForm

@auth.route('/login', methods=["GET","POST"])
def login():
    #TODO valication logic 
    form = LoginForm()

    if form.validate_on_submit():
        
        # fake user - this is for now
        fake_user = {'username': 'tester123', 'password':'test123'}

        if fake_user['username'] is not None and fake_user['password'] == form.password.data.strip():
            #this stores the user in session
            login_user(fake_user['username'], form.remember_me.data)
            #flash message back to user
            flash("You are logged in as: {}.".format(fake_user['username']))
            #next is the userpage that the user wanted to visit
            return redirect(request.args.get('next'))
        flash('Incorrect username or password.')

    return render_template("login.html", form=form)



@auth.route('/signup', methods=["GET", "POST"])
def signup():
    
    form = SignupForm()
    
    if form.validate_on_submit():

        try:
            user = {'username': form.username.date, 'email' : form.email.data, 
                    'password' : form.password.data}
            
            session['username'] = user['username'] 
            
            #login_user(user, True)
            flash(format("Welcome {} to Acme app.", session['username']))
            return redirect(url_for('main.index'))
            
        except RuntimeError as e:
            flash("There were error signing you up" + str(e))
            return render_template("signup.html", form=form)
              
    return render_template("signup.html", form=form)


@auth.route("/logout")
def logout():
    logout_user()
    return redirect(url_for('main.index'))

```


`pip install flask_login`

TODO

## 6. Connecting MS-SQL 

TODO

## 7. Adding authorization to selected pages

TODO