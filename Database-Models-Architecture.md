## Overview
This document provides an overview of the database architecture for our Django project. The main models include `User`, `Video`, `Author`, and `Chat`. Each model is designed to store relevant information and maintain relationships between different entities in our application.

## Models

### User
The `User` model stores information about the users of our application.

**Fields:**
- `id` (AutoField): The unique identifier for each user.
- `username` (CharField): The username of the user.
- `email` (EmailField): The email address of the user.
- `password` (CharField): The hashed password of the user.
- `date_joined` (DateTimeField): The date and time when the user joined the platform.
- `last_login` (DateTimeField): The date and time of the user's last login.

**Relationships:**
- Each user can have multiple videos (`Video`).
- Each user can have multiple authors they follow (`Author`).
- Each user can participate in multiple chats (`Chat`).

### Video
The `Video` model stores static information about Twitch videos.

**Fields:**
- `id` (AutoField): The unique identifier for each video.
- `title` (CharField): The title of the video.
- `twitch_video_id` (CharField): The unique ID of the video on Twitch.
- `author` (ForeignKey to `Author`): The author/streamer of the video.
- `duration` (DurationField): The duration of the video.
- `description` (TextField): A brief description of the video.
- `created_at` (DateTimeField): The date and time when the video was created.
- `thumbnail_url` (URLField): The URL of the video's thumbnail.
- `view_count` (IntegerField): The number of views the video has received.
- `language` (CharField): The language of the video.

**Relationships:**
- Each video is linked to a single author (`Author`).
- Each video can be associated with multiple users (`User`).

### Author
The `Author` model stores information about Twitch authors.

**Fields:**
- `id` (AutoField): The unique identifier for each author.
- `author_id` (CharField): The unique ID of the author on Twitch.
- `name` (CharField): The name of the author.
- `bio` (TextField): A brief biography of the author.
- `followers_count` (IntegerField): The number of followers the author has.
- `profile_image_url` (URLField): The URL of the author's profile image.
- `created_at` (DateTimeField): The date and time when the author profile was created.
- `language` (CharField): The primary language of the author.

**Relationships:**
- Each author can have multiple videos (`Video`).
- Each author can be followed by multiple users (`User`).

### Chat
The `Chat` model stores information about chat messages related to videos.

**Fields:**
- `id` (AutoField): The unique identifier for each chat message.
- `video` (ForeignKey to `Video`): The video associated with the chat message.
- `user` (ForeignKey to `User`): The user who sent the chat message.
- `message` (TextField): The content of the chat message.
- `timestamp` (DateTimeField): The date and time when the chat message was sent.

**Relationships:**
- Each chat message is linked to a single video (`Video`).
- Each chat message is linked to a single user (`User`).

## Relationships Diagram
The relationships between the models are as follows:

- **User-Video**: A user can have multiple videos, but each video can be associated with multiple users.
- **User-Author**: A user can follow multiple authors, and an author can be followed by multiple users.
- **User-Chat**: A user can participate in multiple chats, and each chat is linked to a specific user.
- **Video-Author**: Each video is created by a single author, but an author can have multiple videos.
- **Video-Chat**: Each video can have multiple chat messages, and each chat message is linked to a specific video.
- **Author-Video**: Each author can have multiple videos, but each video is created by a single author.

This setup allows for a flexible and scalable architecture that can accommodate various types of interactions between users, videos, authors, and chats in our application.