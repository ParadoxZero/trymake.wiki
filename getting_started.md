# Getting Started #

This document describes how to get started with developing and
contributing to the [**Trymake**](www.trymake.com) project.

## Setting up Development Environment

> This project is based on python 3.6

1. Clone the project.
    
    ```
    git clone https://gitlab.com/trymake/trymake.git
    ```
2. Install requirements.

    ```
    pip install -r requirements.txt
    ```
3. Migrate database

    By default for development the project uses sqlite3 for due to it's
    ease of use.

    ```
    python manage.py migrate
    ```
4. Insert country data

    ```
    python manage.py insert_country_data
    ```

## Workflow

1. Create an issue

    Everything starts with an **issue**.

    Before writing even a single line of code. An issue needs to be created.
    In that the following details should be mentioned.
    * What are you planing to do?
    * Why must it be done?
    * How are you planing to do? A brief idea of implementation plan.

2. Discuss the issue.
3. Once the proceed is provided, assign the issue to yourself and create a branch ( or more as needed )
4. Checkout and code on that branch.
5. Submit a merge request.
6. Someone will review it.
    * If it passes review it will be merged.
    * Else, changes will be proposed, alter and it will be reviewed again.
7. Proceed to either create an issue, or take up an existing one.
