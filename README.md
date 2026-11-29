# Smart Traffic Monitoring and Analytics Dashboard

College mini project. A React dashboard and a Python Azure Functions API show simulated traffic for six Bengaluru locations.

Congestion is calculated on each response:

```text
congestion_percentage = (vehicle_count / road_capacity) * 100
```

The readings are simulated. This is not a live traffic network, and it is not connected to CCTV, a sensor, or a city feed.

Portfolio: https://cloud-portfolio.apps.grok.bot/projects/smart-traffic

## Deployment status

The repository documents an Azure Storage static website and an Azure Functions app. Both were checked again at 9:51 AM IST on 29 November 2026. Nothing was changed.

| Host | Result |
| --- | --- |
| `https://stsmarttrafficweb5414.z29.web.core.windows.net/` | HTTP 404, error code `WebContentNotFound` |
| `https://func-smart-traffic-dashboard.azurewebsites.net/api/health` | HTTP 403. The page text was “Error 403 - This web app is stopped.” |

Do not claim that the public site or the Function App is running. Local JSON storage is used when Cosmos DB credentials are empty.

## Locations

| ID | Name | Road capacity in the source |
| --- | --- | --- |
| LOC001 | MG Road | 600 |
| LOC002 | Silk Board | 720 |
| LOC003 | Electronic City | 640 |
| LOC004 | Whitefield | 560 |
| LOC005 | Marathahalli | 600 |
| LOC006 | Hebbal | 680 |

Status bands in `backend/congestion.py`:

| Percentage | Status |
| --- | --- |
| 0–40 | LOW |
| 41–65 | MEDIUM |
| 66–85 | HIGH |
| 86 and above | CRITICAL |

HIGH and CRITICAL, above 65 percent, count as congested.

## Architecture

```text
Browser
  → React dashboard
  → Azure Functions, anonymous HTTP
  → Azure Cosmos DB, or a local JSON file when credentials are empty
```

Azure Static Web Apps was not available in the student subscription regions used for this project, so the notes use an Azure Storage static website instead. The API reads the container with `read_all_items()`. That is acceptable for this small simulated set.

## Prediction

`backend/prediction.py` uses a moving average of the last five vehicle counts for a location. It is not a machine-learning model. Example from that file: counts 400, 430, 450, 470, and 460 predict 442.

## Technology

| Piece | Role |
| --- | --- |
| React, Vite, Recharts | Dashboard |
| Python, Azure Functions | HTTP API |
| Azure Cosmos DB | Configured store. Empty credentials use the local JSON file |
| Azure Storage | Documented static website host |
| GitHub Actions | Tests and frontend build. Deploy jobs stay off unless enabled |

## Project structure

```text
smart-traffic-monitoring-analytics-dashboard/
├── frontend/              React dashboard
├── backend/               Azure Functions API and unit tests
├── data/                  Simulated sample readings
├── docs/                  Architecture, API, testing, and deployment notes
└── .github/workflows/     Build, and deploy only when explicitly enabled
```

## Setup

Frontend:

```bash
cd frontend
cp .env.example .env
npm install
npm run dev
```

Backend, in a second terminal:

```bash
cd backend
cp local.settings.json.example local.settings.json
python -m pip install -r requirements.txt
func start
```

`func start` needs Azure Functions Core Tools. The local API address in `backend/function_app.py` is `http://localhost:7071/api`. Leave `COSMOS_ENDPOINT` and `COSMOS_KEY` empty to use the local JSON file. If `VITE_API_BASE_URL` is missing, `frontend/src/services/api.js` calls `http://localhost:7071/api`.

## Environment variables

Names only. Do not commit values.

| Name | Purpose |
| --- | --- |
| `COSMOS_ENDPOINT` | Cosmos DB account URI. Leave empty for the local JSON file |
| `COSMOS_KEY` | Cosmos DB key. Leave empty for the local JSON file |
| `COSMOS_DATABASE` | Database name. The example default is `TrafficDB` |
| `COSMOS_CONTAINER` | Container name. The example default is `TrafficData` |
| `FUNCTIONS_WORKER_RUNTIME` | Set to `python` in the local settings example |
| `AzureWebJobsStorage` | Local Functions storage setting. Use the example value for local development |
| `VITE_API_BASE_URL` | Functions base URL, including `/api` |

GitHub Actions secret names used by `.github/workflows/azure-deploy.yml`, with no values in the source:

- `AZURE_FUNCTIONAPP_NAME`
- `AZURE_FUNCTIONAPP_PUBLISH_PROFILE`
- `AZURE_STORAGE_ACCOUNT`
- `AZURE_STORAGE_KEY`
- `VITE_API_BASE_URL`

The deploy jobs run only when the repository variable `DEPLOY_TO_AZURE` is `true` on a push to `main`. Leave that variable unset. The workflow can still run tests and the frontend build.

## API reference

`backend/function_app.py` registers anonymous HTTP routes. The Functions host prefixes them with `/api`.

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/api/health` | API and storage check |
| GET | `/api/traffic` | Latest readings and history |
| GET | `/api/traffic/analytics` | Summary analytics |
| GET | `/api/traffic/prediction` | Moving-average prediction. Optional `location_id` query |
| POST | `/api/traffic/simulate` | Append a simulated update |
| GET | `/api/traffic/{location_id}` | One location |

Examples are in [docs/api-documentation.md](docs/api-documentation.md).

## Local demonstration

1. Open the dashboard.
2. Show MG Road, Silk Board, Electronic City, Whitefield, Marathahalli, and Hebbal.
3. Explain vehicle count, average speed, and road capacity.
4. Explain congestion as vehicles divided by road capacity, then the LOW, MEDIUM, HIGH, and CRITICAL bands.
5. Click Simulate Traffic Update and show the charts change.
6. Say the prediction is a five-reading moving average and that every reading is simulated.

## Testing and validation

```bash
cd backend
python -m unittest discover -s tests -v
```

This README does not add a new test run. The sample generator is `backend/generate_sample_data.py`.

## Documentation

- [Architecture](docs/architecture.md)
- [API](docs/api-documentation.md)
- [Testing](docs/testing.md)
- [Azure deployment](docs/azure-deployment.md)
- [Implementation](docs/implementation.md)
- [Project report](docs/project-report.md)
- [Viva preparation](docs/viva-preparation.md)

## Limitations

- Every traffic reading shipped with the project is simulated.
- The short-term prediction is a moving average, not a machine-learning model.
- The public hosts checked at 9:51 AM IST on 29 November 2026 were not serving the site.
- The API reads the whole container. That fits this small dataset only.
- HTTP functions are anonymous. Do not paste Cosmos keys or storage keys into the repository.

Ideas such as live sensors, computer vision, and machine-learning forecasts are not implemented.
