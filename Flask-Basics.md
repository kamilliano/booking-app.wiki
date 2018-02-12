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

## 2.  