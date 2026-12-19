# UniBridge -- Freshmen Guidance Portal

## 1. Project Overview

UniBridge is a web-based Freshmen Guidance Portal developed to connect
university freshmen with senior students and make academic and
campus-related guidance easier to access.

The portal provides a shared platform where students can ask questions,
access learning resources, and benefit from the experiences of senior
students. It aims to reduce the difficulty freshmen may face when
adjusting to university life by bringing useful information together in
one place.

### Main Features

-   **Student Registration and Login:** Students can create accounts and
    log in by selecting either the Freshman or Senior role.
-   **Dashboard:** Displays platform activity and information relevant
    to the logged-in student.
-   **Public Q&A:** Freshmen can post academic and university-related
    questions, while Senior students can provide answers.
-   **Resource Library:** Senior students can upload PDF learning
    resources for other students to access.
-   **Study Guidance:** Senior students can share study tips and
    academic guidance.
-   **Campus Guidance:** Provides practical information and advice about
    university and campus life.
-   **Profile Management:** Students can view their account details and
    update their profile picture.

## 2. Technologies Used

  -----------------------------------------------------------------------
  Technology                          Purpose
  ----------------------------------- -----------------------------------
  Python                              Main programming language and
                                      application logic

  Flask                               Web framework for routes, sessions,
                                      form handling, and page rendering

  SQLite                              Database for storing student
                                      accounts, questions, answers,
                                      resources, and guidance posts

  HTML                                Structure of the web pages

  CSS                                 Styling and layout of the portal

  JavaScript                          Client-side interface behaviour
  -----------------------------------------------------------------------

## 3. Setup and Run Instructions

Follow these steps to run UniBridge locally.

### Prerequisites

Make sure the following are installed on your computer:

-   Python 3
-   pip (Python package installer)
-   A web browser

### Step 1: Download or Extract the Project

Download or clone the project repository and open its folder in a
terminal or command prompt.

``` bash
cd UniBridge
```

### Step 2: Create a Virtual Environment

It is recommended to create a virtual environment for the project.

**Windows:**

``` bash
python -m venv venv
venv\Scripts\activate
```

**Linux/macOS:**

``` bash
python3 -m venv venv
source venv/bin/activate
```

### Step 3: Install Dependencies

Install Flask using pip:

``` bash
pip install flask
```

If the project includes a `requirements.txt` file, install all listed
dependencies instead:

``` bash
pip install -r requirements.txt
```

### Step 4: Run the Application

From the project directory, run the main Flask application file:

``` bash
python app.py
```

If your main application file has a different name, replace `app.py`
with that filename.

### Step 5: Open the Portal

Once the Flask development server starts, open the following address in
your web browser:

``` text
http://127.0.0.1:5000/
```

You should now be able to access the UniBridge portal, register as a
Freshman or Senior, and explore the available features.

## 4. Database and Notes

-   The project uses SQLite to store application data in `database.db`.
-   The database contains tables for students, questions, answers,
    resources, study guidance, and campus guidance.
-   Students can register using the Freshman or Senior role.
-   PDF resource uploads are limited to a maximum request size of 10 MB.
-   The application is intended for local project demonstration. Before
    public deployment, the Flask secret key, debug configuration, and
    deployment settings should be reviewed.

