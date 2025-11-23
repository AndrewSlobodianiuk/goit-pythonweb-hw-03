# goit-pythonweb-hw-03

A Python web application project showcasing Python learning paths and courses.

## Description

This project is a web application that displays information about various Python learning tracks including Python Core, Python Web, and Python Data Science courses. It features a simple interface for viewing course information and sending messages.

## Features

- Home page with course information display
- Message submission functionality
- Bootstrap-based responsive design
- Static file serving (HTML, CSS, images)
- JSON-based data storage

## Project Structure

```
.
├── index.html          # Main landing page with course information
├── message.html        # Message submission page
├── error.html          # Error page
├── style.css           # Custom styles
├── logo.png            # Application logo
├── storage/
│   └── data.json       # Message storage
└── pyproject.toml      # Project configuration
```

## Requirements

- Python >= 3.12
- Poetry for dependency management

## Installation

1. Clone the repository
2. Install dependencies using Poetry:

```bash
poetry install
```

## Development

This project uses Ruff for code linting and formatting.

To run the linter:

```bash
poetry run ruff check .
```

## License

This project is part of the GoIT Python Web course assignments.
