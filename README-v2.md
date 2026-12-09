# 🧪 Karl Ziegler & Giulio Natta (1963 Nobel Prize) — Interactive Study Guide

An interactive, single-page web application designed for chemistry students covering the **1963 Nobel Prize in Chemistry** awarded to **Karl Ziegler** and **Giulio Natta** for their pioneering discoveries in high polymers and organometallic catalysis.

---

## 🚀 Hosting on GitHub Pages (Step-by-Step Guide)

Follow these instructions to host this website for free on GitHub Pages:

### Step 1: Create a GitHub Repository
1. Log in to [GitHub](https://github.com) and click the **`+`** icon in the top right to create a **New repository**.
2. Name your repository (e.g., `ziegler-natta-study-guide`).
3. **Important:** Set repository visibility to **Public** *(GitHub Pages requires public repositories on free accounts)*.
4. Check **Add a README file** (or upload this `README.md` later), then click **Create repository**.

### Step 2: Upload `index.html` to the Root Directory
1. In your newly created repository, click **Add file** $\rightarrow$ **Upload files**.
2. Drag and drop the `index.html` file into the upload box.
3. Ensure `index.html` is located directly in the **root (top-level) folder**, not inside a subfolder like `src/` or `dist/`.
4. Click **Commit changes**.

### Step 3: Enable GitHub Pages
1. Go to your repository **Settings** (top navigation tab).
2. In the left sidebar, click **Pages** (under *Code and automation*).
3. Under **Build and deployment**:
   * **Source**: Select `Deploy from a branch`.
   * **Branch**: Select `main` (or `master`).
   * **Folder**: Select `/ (root)`.
4. Click **Save**.

### Step 4: Access Your Live Site
* Your site will be published at:
  `https://<your-username>.github.io/<repository-name>/`
* *Note: GitHub takes 1 to 3 minutes to run the build action. If you get a 404 immediately, wait 2 minutes and refresh.*

---

## 🔧 Troubleshooting 404 Errors

If you encounter a **404 File Not Found** error when opening your live site link:

1. **Check Repository Visibility:** Ensure the repository is set to **Public** under **Settings** $\rightarrow$ **General**.
2. **Verify Branch & Build Status:** Click the **Actions** tab at the top of your repository. Ensure the `pages-build-deployment` workflow shows a green checkmark ($\checkmark$).
3. **Verify File Name:** Confirm that the file is named strictly lowercase **`index.html`** (not `Index.html` or `index.html.txt`).
4. **Direct URL Format:** Make sure you are visiting `https://<your-username>.github.io/<repo-name>/` and **not** the `github.com/...` code repository page.

---

## 📁 Repository Structure

```text
.
├── index.html   # Complete, self-contained single-page web app (HTML + CSS + JS)
└── README.md    # Repository documentation and deployment guide
```

---

## ✨ Features of the Study Guide Web App

* **Interactive Timeline:** Explores key breakthroughs from 1898 to 1979 for both Ziegler and Natta.
* **Stereochemistry Visualizer:** Detailed breakdown of polypropylene tacticity (**Isotactic**, **Syndiotactic**, **Atactic**).
* **Comparative Profile Matrix:** Side-by-side analysis of Ziegler's organo-aluminum catalysis vs. Natta's stereospecific polymerization.
* **Industrial Applications:** Real-world uses of HDPE and isotactic polypropylene.
* **Self-Grading Study Review:** Key questions to test student comprehension.

---

## 💻 Local Preview
To preview the website locally without internet access:
1. Download `index.html`.
2. Double-click `index.html` to open it in any web browser (Chrome, Firefox, Safari, Edge).

---

*Compiled from official Nobel Prize historical archives for educational use.*
