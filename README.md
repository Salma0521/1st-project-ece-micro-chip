# ECE Microchips Website - Deployment Guide

This guide explains how to deploy this website to **GitHub Pages** for free hosting.

## Prerequisites
- A GitHub account.
- Git installed on your computer.

## Step 1: Initialize Git Repository
Open your terminal in this project folder (`c:/Users/AYASHA/OneDrive/Desktop/0521`) and run:

```bash
git init
git add .
git commit -m "Initial commit - ECE Website"
```

## Step 2: Create a Repository on GitHub
1. Go to [GitHub.com](https://github.com) and sign in.
2. Click the **+** icon in the top right and select **New repository**.
3. Name it `ece-microchips-site` (or any name you prefer).
4. **Important**: Make sure it is Public (for free Pages) or Private (if you have Pro).
5. Do **not** initialize with README/gitignore (we already have files).
6. Click **Create repository**.

## Step 3: Push Code to GitHub
Copy the commands shown on the "Quick setup" page (under "...or push an existing repository from the command line"). They will look like this:

```bash
git remote add origin https://github.com/YOUR_USERNAME/ece-microchips-site.git
git branch -M main
git push -u origin main
```
*Replace `YOUR_USERNAME` with your actual GitHub username.*

## Step 4: Enable GitHub Pages
1. Go to your repository page on GitHub.
2. Click on **Settings** (top tab).
3. In the left sidebar, click on **Pages**.
4. Under **Build and deployment** > **Source**, select **Deploy from a branch**.
5. Under **Branch**, select `main` and folder `/ (root)`.
6. Click **Save**.

## Step 5: Live Website
Wait about 1-2 minutes. Refresh the Pages settings page. You will see a banner at the top:
> **Your site is live at `https://YOUR_USERNAME.github.io/ece-microchips-site/`**

Click that link to view your live website!
