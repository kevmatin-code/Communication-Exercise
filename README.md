# ImpactWrite Workshop

A hands-on interactive training site on mastering BLUF and the IAN framework for professional written communication.

## Features

- **Red Pen Challenge**: Interactive examples showing how to eliminate clutter from professional emails
- **IAN Builder**: Practice using the Issue-Analysis-Next framework with real-world scenarios
- **Responsive Design**: Works beautifully on all devices

## Quick Start

Open `index.html` in your browser to run locally.

## Deployment to GitHub Pages

### Step 1: Create a GitHub Repository
1. Go to [github.com/new](https://github.com/new)
2. Name your repository `comms-workshop-site` (or any name you prefer)
3. Add a description: "Interactive written communication workshop"
4. Choose "Public" if you want it accessible to everyone
5. Click "Create repository"

### Step 2: Initialize Git & Push to GitHub
Open PowerShell in the `comms-workshop-site` folder and run:

```powershell
# Initialize git
git init
git add .
git commit -m "Initial commit: ImpactWrite Workshop"

# Add your remote repository
git remote add origin https://github.com/YOUR_USERNAME/comms-workshop-site.git
git branch -M main
git push -u origin main
```

Replace `YOUR_USERNAME` with your GitHub username.

### Step 3: Enable GitHub Pages
1. Go to your repository on GitHub
2. Click **Settings**
3. In the left sidebar, click **Pages**
4. Under "Source", select **Deploy from a branch**
5. Select **main** branch and **/ (root)** folder
6. Click **Save**

Your site will be live at: `https://YOUR_USERNAME.github.io/comms-workshop-site/`

## Technologies Used

- HTML5
- Tailwind CSS (CDN)
- Font Awesome Icons
- Google Fonts (Inter, JetBrains Mono)

## License

© 2024 High-Impact Written Communication Training
