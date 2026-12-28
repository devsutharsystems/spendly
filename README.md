# Spendly

A simple expense tracking application built with Python, Flask, and SQLite.

Spendly helps users manage everyday expenses, organize spending by category, and review their spending history through a straightforward web interface.

## Features

- User registration and login
- Add, edit, and delete expenses
- Categorize expenses
- View expense history
- Filter expenses by date
- Profile and spending summaries
- Analytics dashboard (in development)

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Application logic |
| Flask | Web framework |
| SQLite | Database |
| HTML, CSS, JavaScript | Frontend |
| Pytest | Automated testing |

## Project Structure

```text
spendly/
├── database/       # Database setup and queries
├── static/         # CSS, JavaScript and static assets
├── templates/      # HTML templates
├── tests/          # Automated tests
├── app.py          # Flask application and routes
├── requirements.txt
└── README.md
```

## Getting Started

Follow these steps to run Spendly locally.

### Prerequisites

- Python 3
- pip (Python package installer)
- Git

### 1. Clone the repository

```bash
git clone https://github.com/devsutharsystems/spendly.git
cd spendly
```

### 2. Create a virtual environment

```bash
python3 -m venv .venv
```

Activate it:

**macOS / Linux**

```bash
source .venv/bin/activate
```

**Windows**

```bash
.venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Spendly supports environment variables for application configuration.

#### SECRET_KEY

Flask uses `SECRET_KEY` to sign session cookies.

Generate a secure key for local development:

```bash
export SECRET_KEY="$(python3 -c 'import secrets; print(secrets.token_hex(32))')"
```

Keep this value private and never commit it to the repository.

If `SECRET_KEY` is not provided, Spendly generates a random key when the application starts. Existing sessions will be invalidated when the application restarts.

#### FLASK_DEBUG

Debug mode is disabled by default.

To enable it during local development:

```bash
FLASK_DEBUG=1 python app.py
```

Do not enable debug mode in production.

### 5. Run the application

```bash
python app.py
```

Open the application in your browser:

http://127.0.0.1:5001

## Running Tests

Spendly uses Pytest for automated testing.

Run the test suite from the project root:

```bash
python -m pytest -q
```

## Troubleshooting

### Application won't start

- Make sure your virtual environment is activated.
- Install all required dependencies using `pip install -r requirements.txt`.
- If port `5001` is already in use, stop the process using it before restarting the application.

### Tests won't run

- Confirm that your virtual environment is activated.
- Make sure all dependencies are installed.
- Run the test command from the project's root directory.

### Sessions expire after restarting

If no persistent `SECRET_KEY` is configured, Spendly generates a new random key whenever the application starts. Set a persistent `SECRET_KEY` to avoid invalidating existing sessions on restart.

## Contributing

Contributions, bug reports, and suggestions are welcome.

When contributing:

1. Fork the repository.
2. Create a branch for your changes.
3. Make your changes and test them.
4. Submit a pull request describing your contribution.

Please test your changes before submitting a pull request.

## License

See the repository for licensing information.
