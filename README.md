# Cloud DevOps Mini-Project — 25% scope

This starter project covers a focused portion of the supplied assignment:
- Flask application with a `/health` endpoint
- Automated tests
- Docker image build
- GitHub Actions workflow that tests the app and publishes the image to Docker Hub

## Before publishing
1. Create a **public** GitHub repository named `cloud-devops-project`.
2. Create a **public** Docker Hub repository named `cloud-devops-app`.
3. In GitHub, open **Settings → Secrets and variables → Actions** and add:
   - `DOCKERHUB_USERNAME`: your Docker Hub username
   - `DOCKERHUB_TOKEN`: a Docker Hub access token with permission to push
4. Upload the contents of this folder to the root of your GitHub repository.
   Make sure the hidden `.github` folder and its workflow file are included.
5. Open **Actions → Build and Publish Application** and run the workflow, or push a commit to `main`.

## Local test (Windows PowerShell)
```powershell
py -3.12 -m venv .venv
.venv\\Scripts\\Activate.ps1
python -m pip install -r requirements.txt
python -m pytest -q
python app.py
```
Open `http://127.0.0.1:5000` and `http://127.0.0.1:5000/health`.

## Optional local Docker test
```powershell
docker build -t cloud-devops-app .
docker run --rm -p 5000:5000 cloud-devops-app
```

## Evidence to capture for the report
- GitHub repository page showing the project files
- Successful GitHub Actions run, including passing tests and image publication
- Docker Hub repository showing the `latest` tag
- Browser showing the application and `/health` response

## Scope note
This is a partial implementation, not the full assignment. It does not create EC2 with Terraform, deploy to EC2, or configure scheduled monitoring. Confirm with the instructor that this selected scope meets the permitted 25%.
