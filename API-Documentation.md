## Overview
This document provides detailed information about the API endpoints, including the request methods, parameters, and payloads. The API follows RESTful principles and returns responses in JSON format.

## Endpoints

### User Endpoints

#### Register a New User
- **URL**: `/api/users/register/`
- **Method**: `POST`
- **Description**: Registers a new user.

**Request Payload**:
```json
{
  "username": "string",
  "email": "string",
  "password": "string"
}
```

**Response**:
- **Status**: `201 Created`
- **Body**:
```json
{
  "id": "integer",
  "username": "string",
  "email": "string",
  "date_joined": "datetime"
}
```

#### Login
- **URL**: `/api/users/login/`
- **Method**: `POST`
- **Description**: Logs in a user and returns an authentication token.

**Request Payload**:
```json
{
  "username": "string",
  "password": "string"
}
```

**Response**:
- **Status**: `200 OK`
- **Body**:
```json
{
  "token": "string"
}
```

### Video Endpoints

#### Get All Videos
- **URL**: `/api/videos/`
- **Method**: `GET`
- **Description**: Retrieves a list of all videos.

**Response**:
- **Status**: `200 OK`
- **Body**:
```json
[
  {
    "id": "integer",
    "title": "string",
    "twitch_video_id": "string",
    "author": "string",
    "duration": "duration",
    "description": "string",
    "created_at": "datetime",
    "thumbnail_url": "string",
    "view_count": "integer",
    "language": "string"
  }
]
```

#### Get a Specific Video
- **URL**: `/api/videos/{id}/`
- **Method**: `GET`
- **Description**: Retrieves details of a specific video by ID.

**URL Parameters**:
- `id` (integer): The ID of the video to retrieve.

**Response**:
- **Status**: `200 OK`
- **Body**:
```json
{
  "id": "integer",
  "title": "string",
  "twitch_video_id": "string",
  "author": "string",
  "duration": "duration",
  "description": "string",
  "created_at": "datetime",
  "thumbnail_url": "string",
  "view_count": "integer",
  "language": "string"
}
```

#### Create a New Video
- **URL**: `/api/videos/`
- **Method**: `POST`
- **Description**: Creates a new video.

**Request Payload**:
```json
{
  "title": "string",
  "twitch_video_id": "string",
  "author": "integer",
  "duration": "duration",
  "description": "string",
  "thumbnail_url": "string",
  "view_count": "integer",
  "language": "string"
}
```

**Response**:
- **Status**: `201 Created`
- **Body**:
```json
{
  "id": "integer",
  "title": "string",
  "twitch_video_id": "string",
  "author": "integer",
  "duration": "duration",
  "description": "string",
  "created_at": "datetime",
  "thumbnail_url": "string",
  "view_count": "integer",
  "language": "string"
}
```

### Author Endpoints

#### Get All Authors
- **URL**: `/api/authors/`
- **Method**: `GET`
- **Description**: Retrieves a list of all authors.

**Response**:
- **Status**: `200 OK`
- **Body**:
```json
[
  {
    "id": "integer",
    "author_id": "string",
    "name": "string",
    "bio": "string",
    "followers_count": "integer",
    "profile_image_url": "string",
    "created_at": "datetime",
    "language": "string"
  }
]
```

#### Get a Specific Author
- **URL**: `/api/authors/{id}/`
- **Method**: `GET`
- **Description**: Retrieves details of a specific author by ID.

**URL Parameters**:
- `id` (integer): The ID of the author to retrieve.

**Response**:
- **Status**: `200 OK`
- **Body**:
```json
{
  "id": "integer",
  "author_id": "string",
  "name": "string",
  "bio": "string",
  "followers_count": "integer",
  "profile_image_url": "string",
  "created_at": "datetime",
  "language": "string"
}
```

#### Create a New Author
- **URL**: `/api/authors/`
- **Method**: `POST`
- **Description**: Creates a new author.

**Request Payload**:
```json
{
  "author_id": "string",
  "name": "string",
  "bio": "string",
  "followers_count": "integer",
  "profile_image_url": "string",
  "language": "string"
}
```

**Response**:
- **Status**: `201 Created`
- **Body**:
```json
{
  "id": "integer",
  "author_id": "string",
  "name": "string",
  "bio": "string",
  "followers_count": "integer",
  "profile_image_url": "string",
  "created_at": "datetime",
  "language": "string"
}
```

### Chat Endpoints

#### Get All Chats for a Video
- **URL**: `/api/videos/{video_id}/chats/`
- **Method**: `GET`
- **Description**: Retrieves a list of all chat messages for a specific video.

**URL Parameters**:
- `video_id` (integer): The ID of the video to retrieve chats for.

**Response**:
- **Status**: `200 OK`
- **Body**:
```json
[
  {
    "id": "integer",
    "video": "integer",
    "user": "integer",
    "message": "string",
    "timestamp": "datetime"
  }
]
```

#### Create a Chat Message for a Video
- **URL**: `/api/videos/{video_id}/chats/`
- **Method**: `POST`
- **Description**: Creates a new chat message for a specific video.

**URL Parameters**:
- `video_id` (integer): The ID of the video to create a chat message for.

**Request Payload**:
```json
{
  "user": "integer",
  "message": "string"
}
```

**Response**:
- **Status**: `201 Created`
- **Body**:
```json
{
  "id": "integer",
  "video": "integer",
  "user": "integer",
  "message": "string",
  "timestamp": "datetime"
}
```

## Authentication
- All endpoints require authentication via JWT tokens.
- To obtain a JWT token, use the `/api/users/login/` endpoint.

## Error Handling
- The API returns standard HTTP status codes to indicate the success or failure of an API request.
- Common status codes include:
  - `200 OK`: The request was successful.
  - `201 Created`: The resource was successfully created.
  - `400 Bad Request`: The request was invalid or cannot be otherwise served.
  - `401 Unauthorized`: Authentication credentials were missing or incorrect.
  - `404 Not Found`: The requested resource could not be found.
  - `500 Internal Server Error`: An error occurred on the server.

## Example Requests

### cURL Example for Creating a Video
```sh
curl -X POST "https://yourapi.com/api/videos/" -H "Authorization: Bearer <your_token>" -H "Content-Type: application/json" -d '{
  "title": "Example Video",
  "twitch_video_id": "123456789",
  "author": 1,
  "duration": "00:10:00",
  "description": "An example video.",
  "thumbnail_url": "http://example.com/thumbnail.jpg",
  "view_count": 100,
  "language": "en"
}'
```

### Python Requests Example for Getting All Videos
```python
import requests

url = "https://yourapi.com/api/videos/"
headers = {
    "Authorization": "Bearer <your_token>",
}

response = requests.get(url, headers=headers)
print(response.json())
```

This documentation provides a comprehensive overview of the API endpoints, request methods, parameters, payloads, and examples for interacting with the API.