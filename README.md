# azure-functions-api

Starter HTTP API on Azure Functions (Python v2 programming model).

## Endpoints
- `GET /api/hello?name=Bhaskar`
- `GET /api/health`

## Run locally
```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp local.settings.json.example local.settings.json
func start
```
Requires Azure Functions Core Tools v4.

## Deploy to Azure
1. In the Azure portal: Create a resource -> Function App (Python 3.11, Linux).
2. Open the Function App -> Get publish profile (download it).
3. In this GitHub repo: Settings -> Secrets and variables -> Actions -> New secret
   - Name: `AZURE_FUNCTIONAPP_PUBLISH_PROFILE`
   - Value: the full contents of the downloaded file.
4. Move `deploy.yml.example` to `.github/workflows/deploy.yml` (GitHub web UI: Add file -> Create new file, paste the contents) and set `AZURE_FUNCTIONAPP_NAME` to your Function App name.
5. Push to `main`; the workflow deploys automatically.
