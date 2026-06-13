[README.md](https://github.com/user-attachments/files/28916192/README.md)
# EcoSort Astana

EcoSort Astana is a prototype web app for collecting and sorting organic waste in Astana. The app helps users check their waste with AI, find gardens and greenhouses that accept compostable waste, collect points, and discover eco-partners.

## Features

- AI waste analysis using a trained Roboflow model
- Camera/photo upload support
- Detection boxes and confidence scores
- Compost balance advice
- Interactive Astana map for gardens, greenhouses, and collection points
- Points and rewards system prototype
- Partner registration prototype
- Eco-shop and partner list

## AI Model

The prototype uses a trained Roboflow model:

```text
model_id: ecosort-prjtt/1
```

The model is already connected inside the site, so users do not need to enter an API key or model settings.

## How To Open

Open the file:

```text
index.html
```

or, before uploading to GitHub:

```text
ecosort-roboflow.html
```

The site works in a browser. Internet access is needed for:

- Roboflow AI analysis
- the interactive map

## GitHub Pages

To publish the site:

1. Rename `ecosort-roboflow.html` to `index.html`.
2. Upload `index.html` to the main branch of the GitHub repository.
3. Go to `Settings`.
4. Open `Pages`.
5. Set:

```text
Source: Deploy from a branch
Branch: main
Folder: / (root)
```

6. Click `Save`.
7. Wait 1-2 minutes for GitHub Pages to publish the site.

The site link will look like:

```text
https://your-username.github.io/your-repository-name/
```

## Current Status

This is a working prototype for demonstration purposes. Some features use browser storage, so they are not connected to a real database yet.

Prototype features:

- points are stored locally in the browser
- new partners are stored locally in the browser
- new collection points are stored locally in the browser
- Roboflow API is called directly from the frontend

## Future Backend Plan

For a production version, the app should use a backend:

```text
Frontend -> Backend -> Roboflow
```

The backend should:

- hide the Roboflow API key
- save users and points
- save waste submissions
- store partner and collection point data
- protect the app from spam or too many AI requests

Recommended beginner-friendly stack:

```text
Backend: Node.js + Express or Python + FastAPI
Database: Supabase or Firebase
Hosting: Render, Railway, Vercel, or Fly.io
```

## Project Goal

EcoSort Astana is designed to make organic waste collection easier, more rewarding, and more accessible for people living in Astana.
