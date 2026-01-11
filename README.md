# Open Diary

Diary Site for people to share their personal stories, connect with others, and build a supportive community.

## Features

- Write and publish diary entries
- Read and comment on other users’ stories
- Secure user authentication
- Categorize and tag stories
- React to your favorite diaries

## Tech Stack

- **Backend:** Ruby on Rails
- **Frontend:** HTML, Tailwind CSS, JavaScript
- **Database:** PostgreSQL
- **Other Tools:** Devise for authentication, Active Storage for file uploads

## 💡 Inspiration: Why is the app created?

OpenDiary started as a personal learning project for me to actually build and practice what I have learnt with Full-stack Devlopment. At first, the idea was to create a simple blog website where I could write down my coding experiences and document what I’ve learned, as a private blog.

As I continue to work on the project, I realized it could be more than just my personal blog. It could be a hub where everyone can share their own experiences, whether technical or personal, and they can feel comfortable to engage or follow other people and interact with them. The app is like a more special version of today's social media app, since its purpose is for us to share our learning journey, connect with like-minded people, and grow together.

The app allows users to:

- Write and store their stories or learning notes privately, like a personal diary
- Share posts publicly to connect with others and inspire the community
- Download and use it as a blogging app to track progress and growth

## Getting Started

This project has not been deployed. Developers can set it up locally using the steps below and extend its development or use it as a personal diary.

### 1. Prerequisites

- Ruby **3.4.4**
- Rails **8.0.2**
- PostgreSQL installed and running

### 2. Clone the repository

```bash
git clone https://github.com/your-username/Open-Diary-Site.git
cd Open-Diary-Site
```

### 3. Install dependencies

```bash
bundle install
```

### 4. Database Setup

Create and initialize the database:

```bash
rails db:create
rails db:migrate
rails db:seed
```

This will create the PostgreSQL database, run migrations, and populate it with seed data.

### 5. Running the Development Server

Start the development server:

```bash
rails server
```

Open [http://localhost:3000](http://localhost:3000) in your browser to access the application.

## Usage Guide

### Creating an Account

![Sign in using Google OAuth](./public/sign-in.gif)

### Dashboard and Functionalities

![Walkthrough](./public/demo.gif)

![Walkthough](./public/post.gif)

### Discovering & Engaging

- **Explore Posts:** View public posts from other users on the feed
- **Read & Comment:** Click on any post to read it in full and leave comments
- **Like Posts:** Show appreciation by liking posts you enjoy
- **Follow Users:** Click follow on a user's profile to see their posts in your feed

### Profile Management

- Visit your profile to view all your posts
- Edit your profile information
- View your followers and the users you follow

## Final Note

You can also use Open Diary as your personal private diary. Create posts saved as drafts or mark entries private so only you can view them — great for tracking personal progress, ideas, or private reflections.

## License

This project is licensed under the MIT License - See the [LICENSE](LICENSE) file for details.

© 2025 Nhi Nguyen. All rights reserved.

## Ownership

This project was created and is maintained by Nhi Nguyen (Justine). All contributions are welcome, and ownership remains with the original author.
