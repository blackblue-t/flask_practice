# Flask Test Project

This project is a collection of simple Flask examples, each contained in its own directory.

## Subdirectories

### `simple/`

This directory contains basic Flask examples.

*   **Files:**
    *   `flask_hello.py`: A simple "Hello, World!" app.
    *   `flask_get_info_from_args`: Shows how to get data from URL arguments.
    *   `flask_get_form_data.py`: Demonstrates handling form data.
*   **To Run:**
    ```bash
    python simple/flask_hello.py
    ```
    or
    ```bash
    python simple/flask_get_info_from_args.py
    ```
    or
    ```bash
    python simple/flask_get_form_data.py
    ```

### `add_pics_css/`

This directory contains a Flask app that demonstrates how to serve static files like CSS and images.

*   **Files:**
    *   `app.py`: The main Flask application.
    *   `static/css/mystyle.css`: A CSS file.
    *   `static/image/cat.jpg`: An image file.
*   **To Run:**
    ```bash
    python add_pics_css/app.py
    ```
    Then open your browser to `http://127.0.0.1:5000/hello_cat`

### `flask_with_crawler/`

This directory contains a Flask app that integrates a simple web scraper for PTT.

*   **Files:**
    *   `app.py`: The main Flask application.
    *   `simple_crawler.py`: A simple web scraper that uses `requests` and `BeautifulSoup`.
*   **To Run:**
    ```bash
    pip install requests beautifulsoup4
    python flask_with_crawler/app.py
    ```
    Then open your browser to `http://127.0.0.1:5000/pttcrawler`

### `simple_flask_with_easy_program/`

This directory contains a Flask app that integrates with other Python scripts.

*   **Files:**
    *   `app.py`: The main Flask application.
    *   `poker.py`: A script that simulates dealing a deck of cards.
    *   `series.py`: A script that calculates a number in a sequence.
*   **To Run:**
    ```bash
    python simple_flask_with_easy_program/app.py
    ```
    Then you can access the following routes:
    *   `http://127.0.0.1:5000/series?n=10`
    *   `http://127.0.0.1:5000/poker`
