
# Lab LangChain

This project is a laboratory for experiments with AI applications using LangChain in Python.

## Project Structure

- `src/`: Main source code
  - `app.py`: Main application
  - `config.py`: Configuration
  - `model.py`: AI models
  - `index.html`: Web interface
- `tests/`: Automated tests
- `pyproject.toml`: Python project configuration
- `uv.lock`: Dependency management

## Installation

**Attention:** To use the AI features, you will need to obtain API keys from IBM Cloud or Watsonx AI. Sign up on the platforms and generate your credentials to configure access in the project.

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd lab_langchain
   ```
2. Create and activate a virtual environment:
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```
3. Install the dependencies:
   ```bash
   pip install -r requirements.txt
   # or use pyproject.toml with poetry or uv
   ```

## Usage

Run the main application:
```bash
python src/app.py
```

## Tests

To run the tests:
```bash
pytest tests/
```

## License

This project is licensed under the MIT license.
