# Hi-Story

**Hi-Story** is a free web-based platform where users can discover, read, and share stories.

🌐 **Live Website:** [https://www.hi-story.my.id/](https://www.hi-story.my.id/)

## Features

- Story publishing and discovery.
- Chapter and section management.
- Google OAuth authentication.
- Story bookmarks.
- Image uploads.
- Free access for everyone.

## Tech Stack

[![My Skills](https://skillicons.dev/icons?i=js,nodejs,express,mysql,html,css,git)](https://skillicons.dev)

## Getting Started

Clone the repository:

```bash
git clone https://github.com/Rsf21/hi-story.git
cd hi-story
```

Install dependencies:

```bash
npm install
```

Configure your `.env` file, then run:

```bash
npm run dev
```

## Learning Journey

Built as part of my journey in learning backend development, database management, authentication, and software engineering practices.

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/Rsf21/hi-story.git
cd hi-story
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Configure Environment Variables

Create a `.env` file in the root directory of the project.

Add the following environment variables:

```env
# Database Configuration
DB_HOST=
DB_USER=
DB_PASSWORD=
DB_NAME=
DB_PORT=

# Google OAuth
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
GOOGLE_CALLBACK_URL=

# Supabase Storage
SUPABASE_URL=
SUPABASE_SERVICE_ROLE_KEY=

# Session
SESSION_SECRET=
```

Replace the empty values with your own credentials.

**Important:** Never share your `.env` file or commit it to GitHub. Make sure `.env` is included in your `.gitignore` file.

### 4. Run the Application

```bash
npm run dev
```

The application will start in development mode.

## Author

**Reza Septa Fauziansyah**

Founder & Developer of Hi-Story.

---

*Learning never stops. Building one project at a time.*
