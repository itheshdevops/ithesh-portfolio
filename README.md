# Ithesh Gattu — DevOps Portfolio

React + Vite + Tailwind CSS portfolio site.

## Run locally
1. Install Node.js (LTS).
2. Unzip this project.
3. In the project folder:
   ```bash
   npm install
   npm run dev
   ```
4. Open the local URL Vite displays.

## Build
```bash
npm run build
npm run preview
```

## Resume
Place your resume PDF at `public/Ithesh_Resume.pdf` to enable the hero download link.

## Deploy to Azure Static Web Apps
1. Push this project to GitHub.
2. Create an Azure Static Web App and connect your repository.
3. Configure build settings:
   - App location: `/`
   - API location: (leave empty)
   - Output location: `dist`
4. Azure can generate a GitHub Actions workflow for deployment.

## Personalize
Update project details in `src/main.jsx`; replace any metrics or descriptions that you don't want to publicly disclose. The case studies are generalized from the resume and omit client-confidential details.
