# Matuszakowie

This is a website dedicated to my late grandparents.

It is also a personal project that helps me maintain my new web development skills and also learn more about web development.

## Technologies

- HTML
- Sass (SCSS)
- JavaScript
- Jekyll
- Docker for local development

## Published website

Visit the website: https://veszna.github.io/Matuszakowie/

## Running the project locally

### Prerequisites

- Git
- Docker Desktop
- Visual Studio Code
- Live Sass Compiler extension in VS Code

### Start the website

1. Open Docker Desktop and wait until it is running.
2. Open the Matuszakowie project folder in Visual Studio Code.
3. Open a terminal in the project folder.
4. Start the Jekyll development server:
`docker compose up`
5. Open http://localhost:4000 in your browser.
6. If you are working on the SCSS, start Watch Sass in VS Code to compile the SCSS into CSS.

### Stop the website

1. In the terminal running Docker Compose, press Ctrl + C.
2. If necessary, run:
`docker compose down`

## Publishing changes

1. Test the changes locally.
2. Save and commit the changes with Git.
3. Push the commits to the main branch on GitHub.
4. Check the Actions tab in GitHub to confirm that the Pages deployment succeeds.

Changes may take a short time to appear on the published website.