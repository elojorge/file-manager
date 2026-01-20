# File Manager

A comprehensive file management system built with Python and Flask.

## Features

- Upload and download files
- File organization with folders
- File search and filtering
- File sharing with permissions
- Version control for files
- Compression support
- Cloud storage integration
- User management

## Installation

```bash
git clone git@github.com:elojorge/file-manager.git
cd file-manager
pip install -r requirements.txt
```

## Running

```bash
python app.py
```

## API Endpoints

- `GET /api/files` - List files
- `POST /api/upload` - Upload file
- `GET /api/download/:id` - Download file
- `DELETE /api/files/:id` - Delete file
- `PUT /api/files/:id` - Update file
- `POST /api/folders` - Create folder
- `GET /api/search` - Search files

## Tech Stack

- Flask
- Python 3.9+
- SQLite/PostgreSQL
- Werkzeug

## License

MIT License
