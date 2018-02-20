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

