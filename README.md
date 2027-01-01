# Priyanka Selvam | Portfolio

Static portfolio for Priyanka Selvam, a software engineer building generative AI and LLM applications.

`resume.pdf` is the public resume and omits the phone number. Keep private application copies outside this repository.

## Local preview

From the repository root, run `python3 -m http.server 8000 --bind 127.0.0.1` and open <http://127.0.0.1:8000/>.

## Hosting

- [Azure Static Web Apps](https://gray-pond-0bc8eab10.6.azurestaticapps.net/) deploys continuously from GitHub using the portal-generated workflow.
- [GitHub Pages mirror](https://priyanka-selvam.github.io/portfolio/) serves the same static files from `main`.

For Azure Static Web Apps, choose **GitHub** as the source, select the `main` branch, set **Build Presets** to **Custom**, and set **App location** to `/`. Leave **API location** and **Output location** blank. Azure generates the deployment workflow when you create the app.

GitHub Pages can serve the same files using **Deploy from a branch** → **main** → **/ (root)**.
