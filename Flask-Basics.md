## 1. Flask basics

Environment I work on: Python 3.6.2

Prerequisites:
`pip install flask`

Create a new application.py file with following code: 

`#/usr/bin/python`
`from flask import Flask`

`app = Flask(__name__)`

`@app.route("/")`
`def index():`
    `return "Hello"`

`if __name__ == '__main__':`
    `app.run()`

Execute the above app by running the script.

When you navigate to http://127.0.0.1:5000 your HTTP request should return you string value from index function.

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
The main module will contain all the routes to the pages that will require authorisation. In the main __init__.py file insert the below code. Blueprint is kind of application extension that can be registered at configuration. When project grows it nice to have more granularity.

```
from flask import Blueprint

main = Blueprint('main', __name__)

from . import views
```
