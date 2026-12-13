# Calculator API (Flask)

A Flask app with a web form and a JSON API for add, subtract, multiply and divide. The API was tested with Postman.

## Routes

| Method | Route | Input | Returns |
|---|---|---|---|
| GET | `/` | none | Calculator web form |
| POST | `/math` | form data | HTML result page |
| POST | `/postman_action` | JSON | JSON result |

Example request body for `POST /postman_action`:

    {"operation": "add", "num1": 10, "num2": 5}

Supported operations: add, subtract, multiply, divide.

## Postman test

![Postman test](postman-test.png)

## Run locally

    git clone https://github.com/vishwakarmaaman3885/calculator-api-flask.git
    cd calculator-api-flask
    pip install -r requirements.txt
    python app.py

Open http://127.0.0.1:5000 in your browser.

## Tech stack

Python, Flask, HTML, CSS, Postman
