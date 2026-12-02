# Manikandan M — Front-end Portfolio

A responsive, multi-page personal portfolio built using **HTML5, CSS3, JavaScript and Bootstrap 5**. It is a static front-end project: no backend, database, server code or build process is required.

## Pages
- `index.html` — Home / introduction
- `about.html` — About, portrait and skills
- `projects.html` — Project list
- `project.html?id=lifi` — Project detail page
- `resume.html` — Resume summary and PDF download
- `contact.html` — Email, phone, LinkedIn and GitHub links

## Run locally
Open `index.html` in a browser. An internet connection is needed for Bootstrap and Google Fonts CDN resources.

## Publish on GitHub + Vercel
1. Create a GitHub repository, for example `manikandan-portfolio`.
2. Extract this ZIP and upload all files and the `assets` folder to the repository root.
3. Commit and push the files.
4. In Vercel, choose **Add New → Project**, import the GitHub repository.
5. Keep Framework Preset as **Other**. Leave Build Command and Output Directory empty (or use `.` if prompted). Deploy.
6. Every later push to the connected GitHub branch can trigger a new deployment.

## Personal details
The portfolio content and links are based on the supplied resume. Update the text in the HTML files if any details change. Replace `assets/Manikandan_Resume.pdf` whenever you upload a revised resume.

## Add another project
Duplicate the project card in `projects.html`, create a matching detail page (or reuse `project.html`), and link the card to it. Add your real source-code repository/demo link when that project is uploaded. No project source code was supplied for this first version, so the Li-Fi page currently presents the resume description rather than pretending to provide a live demo.
