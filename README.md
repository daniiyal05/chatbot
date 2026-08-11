# Build2Bot

Build2Bot is a front-end dashboard concept for an AI chatbot platform that lets users create, manage, and deploy chatbots trained on website content and PDF documents.

## Overview

This project is a static web app UI designed to help users:

- view chatbot analytics and activity
- manage multiple AI chatbots
- create new chatbot configurations
- train bots using website URLs and PDF uploads
- embed or deploy the chatbot on a website

The app includes a responsive dark-mode dashboard, navigation panels, form areas, upload interactions, and embedded code snippets.

## Features

- Dashboard with key usage metrics
- Sidebar-based navigation
- Chatbot management list
- New chatbot creation flow
- Website and PDF training sources
- Embed/deploy configuration section
- Analytics visualizations
- Responsive layout for desktop and smaller screens

## Tech Stack

- HTML5
- CSS3
- JavaScript

## Project Structure

```text
.
├── index.html
├── README.md
└── assets (if added later)
```

## Run Locally

Because this is a static HTML project, you can open it directly in a browser or serve it locally.

### Option 1: Open directly

- Open `index.html` in your browser.

### Option 2: Use a local web server

From the project directory, run:

```bash
python -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

## Screens Included

- Dashboard
- My Chatbots
- Create New Chatbot
- Website Sources
- PDF Documents
- Embed & Deploy
- Analytics

## Notes

This repository currently contains the front-end interface and demo interactions for a chatbot builder product concept. It does not include a backend, AI model integration, or real data storage.

## License

This project is provided as a sample/demo interface. Add a license file if you want to publish it publicly on GitHub.

## Future Improvements

- connect the UI to a real backend API
- add authentication and user accounts
- integrate with real LLM services
- implement chatbot conversation testing
- support actual PDF parsing and website indexing
- add deployment and analytics tracking



Made by Daniyal