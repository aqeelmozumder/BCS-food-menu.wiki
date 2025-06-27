# Deployment

This project uses a **Continuous Integration/Continuous Deployment (CI/CD)** pipeline with **GitHub Actions** to automatically deploy the website to **Firebase Hosting**.  
You do **not** need to deploy manually from your computer.

---

## How it Works

The deployment process is triggered every time a change is pushed to the `main` branch of the GitHub repository.

1. **Push to GitHub**  
   A developer makes changes locally and runs: `git push` to send the new commits to the `main` branch on GitHub.

2. **GitHub Actions Trigger**  
This push automatically triggers the deployment workflow defined in the `.github/workflows/` directory of the project.

3. **Deploy to Firebase**  
The GitHub Actions workflow:
- Checks out the latest code
- Builds the project (if needed)
- Deploys the contents of the `public` directory to **Firebase Hosting**

The entire process is automated.  
Once the workflow completes successfully, the changes are live on the production URL.

---

## How to Make Changes Live

1. Make sure all your local code changes are saved.
2. Open a terminal and navigate to the project's root directory.
3. Add your changes to Git: `git add .`
4. Commit your changes with a descriptive message: `git commit -m "Your descriptive message"`
5. Push the changes to the main branch: `git push`

---

## Troubleshooting a Failed Deployment

If you push a change and it doesn’t appear on the live site, the first place to check is the GitHub Actions log:

1. Navigate to the project repository on GitHub.
2. Click the **"Actions"** tab.
3. You will see a list of workflow runs. Find the most recent one.

- If it has a **red X**, the deployment failed.  
Click on the workflow name to view the logs and identify the error. Common errors include build failures or authentication problems with Firebase.

- If it has a **green check mark**, the deployment was successful.  
If your changes still aren't visible, it might be a caching issue. Try clearing your browser cache or the Xibo player's cache.

---





