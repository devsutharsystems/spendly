# Spendly

A simple expense tracking application built with Python, Flask, and SQLite.

## Features

- User registration and login
- Add, edit, and delete expenses
- Categorize expenses
- View expense history
- Filter expenses by date
- Profile and spending summaries
- Analytics dashboard (in development)

## Tech Stack

- Python
- Flask
- SQLite
- HTML, CSS, JavaScript
- Pytest

## Project Structure

```text
spendly/
├── database/       # Database setup and queries
├── static/         # CSS, JavaScript and static assets
├── templates/      # HTML templates
├── tests/          # Automated tests
├── app.py          # Flask application and routes
└── requirements.txt
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/devsutharsystems/spendly.git
cd spendly
```

### 2. Create a virtual environment

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the application

```bash
python app.py
```

Open http://127.0.0.1:5001 in your browser.

## Running Tests

Run the automated test suite using:

```bash
python -m pytest -q
```

## Troubleshooting

### Application won't start

- Make sure your virtual environment is activated.
- Install the required dependencies using `pip install -r requirements.txt`.
- If port `5001` is already in use, stop the process using it before restarting the application.

### Tests won't run

- Confirm that your virtual environment is activated.
- Make sure all dependencies are installed.
- Run the test command from the project's root directory.

## Contributing

Contributions, bug reports, and suggestions are welcome.

Please test your changes before submitting a pull request.

## License

See the repository for licensing information.
