# BlogCraft – Modern Blogging Platform

## Project Overview

BlogCraft is a modern, responsive blogging website built using React and Tailwind CSS. It provides a user-friendly platform where readers can explore blog posts, search for articles, interact with authors, and manage their profiles.

The platform also includes author tools that allow users to create, edit, publish, and manage blog posts through a simple dashboard.

This project uses mock data instead of a backend and utilizes browser storage to simulate authentication, comments, likes, and bookmarks.

## Objectives

- Build a modern and responsive blogging platform.
- Provide a smooth and user-friendly reading experience.
- Allow users to create and manage blog posts.
- Implement interactive features without requiring a backend.
- Practice frontend development using React and Tailwind CSS.

## Technologies Used

- **React.js** – Building reusable UI components.
- **Tailwind CSS** – Styling and responsive layouts.
- **JavaScript (ES6+)** – Application functionality.
- **React Router** – Navigation and routing.
- **Local Storage** – Simulating authentication and saving user interactions.
- **Markdown** – Writing and formatting blog articles.

## Features

### 1. Home Page
- Display recent and featured blog posts.
- Blog cards with titles, images, excerpts, authors, dates, and reading times.
- Clean and modern user interface.
- Responsive layout for all devices.

### 2. Blog Reading
- Dedicated blog post pages.
- Full article content with readable typography.
- Support for images and code blocks.
- Social sharing options.

### 3. Search and Navigation
- Search blog posts by title and keywords.
- Filter posts by categories and tags.
- Pagination for browsing articles.
- Clean URL navigation.

### 4. User Authentication
- User registration and login pages.
- Simulated authentication using browser storage.
- User profile page.
- Login and logout functionality.

### 5. User Interactions
- Like blog posts.
- Add and manage bookmarks.
- Post comments.
- Share articles.
- Newsletter subscription form.

### 6. Author Dashboard
- Dashboard for managing blog posts.
- View published posts and drafts.
- Create new blog posts.
- Edit existing posts.
- Delete blog posts.
- Manage personal content.

### 7. Markdown Editor
- Create and edit blog articles using Markdown.
- Live preview while writing.
- Image upload functionality.
- Support for headings, links, lists, and code blocks.

### 8. Additional Features
- Dark mode and light mode.
- Loading states and error messages.
- Custom 404 error page.
- About page.
- Contact page.
- Responsive header, navigation menu, and footer.

## UI/UX and Performance

- Mobile-first responsive design.
- Optimized images and lazy loading.
- Code splitting for improved performance.
- Semantic HTML structure.
- Accessible navigation and keyboard support.
- Alternative text for images.
- Good color contrast.
- SEO-friendly page titles and meta descriptions.
- Social media preview metadata.

## Project Structure

```text
BlogCraft/
│
├── public/
│   └── images/
│
├── src/
│   ├── assets/
│   ├── components/
│   ├── pages/
│   ├── data/
│   ├── context/
│   ├── hooks/
│   ├── layouts/
│   ├── utils/
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
│
├── package.json
├── index.html
└── README.md
```

## Installation and Setup

### Step 1: Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
```

### Step 2: Navigate to the Project Folder

```bash
cd BlogCraft
```

### Step 3: Install Dependencies

```bash
npm install
```

### Step 4: Start the Development Server

```bash
npm run dev
```

### Step 5: Open in Browser

Visit:

```text
http://localhost:5173
```

## Data Management

BlogCraft currently uses mock data to display blog posts and simulate backend functionality.

Browser Local Storage is used to simulate:

- User authentication.
- User profile information.
- Comments and likes.
- Bookmarked posts.
- Newsletter subscriptions.
- Blog post management.

No backend or database is required for the current version.

## Future Enhancements

- Backend integration using Node.js and Express.js.
- Database integration using MongoDB.
- Real user authentication and authorization.
- Cloud-based image storage.
- Admin panel and content moderation.
- Email notifications.
- Advanced blog analytics.
- Deployment with a custom domain.

## Project Status

Currently under development.

## Author

**Shalini Devi V**

B.Sc Computer Science with Artificial Intelligence

## License

This project is developed for educational and portfolio purposes.
