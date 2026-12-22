# FastAPI Photo & Video Sharing

A full-stack photo and video sharing application built with **FastAPI, Streamlit, SQLAlchemy, JWT Authentication, and ImageKit**.

Users can create accounts, log in, upload photos and videos, view a shared feed, and delete their own posts.

## Features

- **User Authentication:** Register and log in using email and password.
- **JWT Authentication:** Secure API endpoints using bearer tokens.
- **Photo Upload:** Upload images from the frontend.
- **Video Upload:** Upload supported video formats.
- **Cloud Media Storage:** Store uploaded media using ImageKit.
- **Media Feed:** Retrieve and display uploaded posts.
- **Post Management:** Delete your own posts.
- **Database Integration:** Store user accounts and post information using SQLAlchemy and SQLite.
- **Media Optimization:** Use ImageKit URL transformations for media delivery.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Backend programming language |
| FastAPI | REST API development |
| Streamlit | Frontend interface |
| SQLAlchemy | Database ORM |
| SQLite | Database |
| FastAPI Users | User authentication |
| JWT | Token-based authentication |
| ImageKit | Cloud media storage and delivery |
| Uvicorn | ASGI server |

## Project Structure

```text
FastAPIPhotoVideoSharing/
│
├── app/
│   ├── app.py          # FastAPI application and API endpoints
│   ├── db.py           # Database configuration and models
│   ├── users.py        # Authentication and user management
│   ├── images.py       # ImageKit configuration
│   └── schemas.py      # Pydantic schemas
│
├── frontend.py         # Streamlit frontend
├── main.py             # Application entry point
├── .env                # Environment variables (not committed)
├── .gitignore
├── pyproject.toml
└── README.md
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/fastapi-photo-video-sharing.git
```

### 2. Navigate into the project

```bash
cd fastapi-photo-video-sharing
```

### 3. Install dependencies

If the project includes `pyproject.toml`:

```bash
uv sync
```

### 4. Configure ImageKit

Create an ImageKit account at:

https://imagekit.io/

Obtain your ImageKit credentials and create a `.env` file in the project root.

Add:

```env
IMAGEKIT_PRIVATE_KEY=your_private_key
IMAGEKIT_PUBLIC_KEY=your_public_key
IMAGEKIT_URL=https://ik.imagekit.io/your_imagekit_id
```

**Security:** Never upload your `.env` file or private keys to GitHub.

### 5. Start the FastAPI backend

Open your first terminal:

```bash
uv run python main.py
```

Backend:

```text
http://localhost:8000
```

API documentation:

```text
http://localhost:8000/docs
```

### 6. Start the Streamlit frontend

Open a second terminal:

```bash
uv run streamlit run frontend.py
```

Frontend:

```text
http://localhost:8501
```

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/auth/register` | Register a new user |
| POST | `/auth/jwt/login` | Authenticate a user |
| GET | `/users/me` | Get current user information |
| POST | `/upload` | Upload a photo or video |
| GET | `/feed` | Retrieve posts |
| DELETE | `/posts/{post_id}` | Delete a post |

Some endpoints require JWT authentication.

## How It Works

```text
                 USER
                   |
                   v
          STREAMLIT FRONTEND
                   |
                   v
             FASTAPI BACKEND
                   |
          +--------+--------+
          |                 |
          v                 v
     AUTHENTICATION     MEDIA UPLOAD
          |                 |
          v                 v
      JWT TOKENS          IMAGEKIT
                            |
                            v
                      MEDIA STORAGE
                            |
                            v
                      MEDIA URL
                            |
                            v
                       SQLITE DB
                            |
                            v
                     DISPLAY IN FEED
```

## Environment Variables

| Variable | Description |
|---|---|
| `IMAGEKIT_PRIVATE_KEY` | Private ImageKit API key |
| `IMAGEKIT_PUBLIC_KEY` | Public ImageKit API key |
| `IMAGEKIT_URL` | ImageKit URL endpoint |

## Future Improvements

- Follow and unfollow users.
- Like and comment on posts.
- User profile pages.
- Search users and posts.
- Pagination for the feed.
- Improved video processing.
- Deploy the application online.

## Author

**Yohannes Alemayehu**

Software Engineering Student | Aspiring AI/ML Engineer | Backend Developer
- GitHub: https://github.com/yohannesalemayehu1012

## License

This project is available for educational and learning purposes. Add a formal license if you intend to specify reuse and distribution permissions.