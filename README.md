# GitHub Finder

This is a simple web application built with Python and Flask that allows you to search for a GitHub user and see their profile information and repositories.

## Features

- Search for any GitHub user by their username.
- View user's profile information (name, bio, followers, following, etc.).
- View a list of the user's public repositories.

## Setup and Run

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/OmerSevgi/GitHub_Finder.git
    cd GitHub_Finder
    ```

2.  **Create a virtual environment (recommended):**
    ```bash
    python -m venv venv
    venv\Scripts\activate  # On Windows
    # source venv/bin/activate  # On macOS/Linux
    ```

3.  **Install the dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

4.  **Run the application:**
    ```bash
    python app.py
    ```

5.  Open your web browser and go to `http://127.0.0.1:5000` to use the application.

## How to Use

-   Enter a GitHub username in the input field.
-   Click the "Search" button.
-   The user's profile information and repositories will be displayed on the page.
