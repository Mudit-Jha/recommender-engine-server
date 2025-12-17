# Recommender Engine Server

A Flask application with a simple "Hello World" endpoint.

## Setup

### Using Virtual Environment (Recommended)

1. Create a virtual environment:
```bash
python -m venv venv
```

2. Activate the virtual environment:
   - On macOS/Linux:
   ```bash
   source venv/bin/activate
   ```
   - On Windows:
   ```bash
   venv\Scripts\activate
   ```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

4. Run the application:
```bash
python app.py
```

The server will start on `http://localhost:5000`

### Without Virtual Environment

If you prefer not to use a virtual environment:

1. Install dependencies:
```bash
pip install -r requirements.txt
```

2. Run the application:
```bash
python app.py
```

**Note:** When you're done working, you can deactivate the virtual environment by running:
```bash
deactivate
```

## Endpoints

### GET /
Returns "Hello World" as JSON.

**Response:**
```json
{
  "message": "Hello World"
}
```