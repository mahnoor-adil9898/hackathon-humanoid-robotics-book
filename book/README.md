# Humanoid Robotics: An Interactive Textbook

This is the source code for the book "Humanoid Robotics: An Interactive Textbook". This book is built using Docusaurus, a modern static website generator.

## Getting Started

1.  **Install dependencies:**
    ```bash
    npm install
    ```
2.  **Start the development server:**
    ```bash
    npm run start
    ```
    This command starts a local development server and opens up a browser window. Most changes are reflected live without having to restart the server.
3.  **Build the project:**
    ```bash
    npm run build
    ```
    This command generates static content into the `build` directory and can be served using any static contents hosting service.

## Writing Content

The content of the book is located in the `docs` directory. Each subdirectory in `docs` represents a chapter of the book. To add content, create new markdown files (`.md` or `.mdx`) inside the appropriate chapter directory.

The sidebar is automatically generated from the directory structure of the `docs` directory.

## Deploying the Book

The book can be deployed to any static hosting service, such as GitHub Pages, Vercel, or Netlify. For more information on deployment, see the [Docusaurus deployment documentation](https://docusaurus.io/docs/deployment).
