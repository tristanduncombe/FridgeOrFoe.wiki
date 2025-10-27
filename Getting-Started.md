This short guide helps you get FridgeOrFoe running locally and explains the common development and troubleshooting steps.

## Prerequisites
- Docker & Docker Compose
- Node.js (for local UI development) — optional if using Docker
- Python 3.9+ (for backend development) — optional if using Docker

## Quick start (recommended — Docker)
From project root:

```sh
# build and start all services
docker compose up --build
```

Services:
- API: http://localhost:8000 — docs: http://localhost:8000/docs
- UI: http://localhost:3000

Stop:
```sh
docker compose down
```

## Run services individually (dev)
- API (local dev):
  1. cd api
  2. create a virtualenv, install requirements
  3. export any env vars (see Environment)
  4. uvicorn main:app --reload --host 0.0.0.0 --port 8000

- UI (local dev):
  1. cd ui
  2. npm install
  3. npm run dev
  4. Open http://localhost:3000

- Pi client (test mode):
  - Edit BACKEND_BASE_URL in client/main.py then run:
    python client/main.py
  - Note: The README now documents a cloud demo and clarifies that the client was tested on Raspberry Pi 5; the project assumes Pi 5+ for the libgpiod GPIO flow and the example uses GPIO pin 18.

## Common workflow (how the system behaves)
- Add item:
  - UI uploads a person photo + three password photos to POST /inventory/items.
  - Backend saves person image, computes fingerprints from password photos (not stored), creates the inventory record and briefly unlocks the fridge.

- Remove item:
  - UI uploads three attempt photos to POST /inventory/items/{id}/unlock.
  - Backend compares fingerprints; on match it removes item and briefly unlocks.

## Important environment variables / config
- CORS_ORIGINS — allowed origins for the API
- UNLOCK_WINDOW_SECONDS — how long the lock stays open on success
- UNLOCK_THRESHOLD — matching threshold used when comparing fingerprints
- BACKEND_BASE_URL — used by the Pi client and UI proxy when running outside Docker

Check `api/main.py` for defaults and runtime configuration.

## Persistence & uploads
- Person photos are stored in the `api/images` directory inside the API container (mapped to Docker volume `api_images`).
- Password photos used to build fingerprints are processed transiently and not persisted.

## Troubleshooting
- API DB issues: inspect the API container logs and docker-compose health checks.
- Camera access: confirm browser permissions and device camera availability.
- Image upload errors: check server logs for 400/500 responses; verify content-type and multipart payloads.
- GPIO on Pi: the client uses libgpiod; run on a device with the right permissions and kernel drivers.

## Testing tips
- Use the UI to exercise the add/remove flows; API docs at /docs allow manual requests and quick debugging.
- For debugging fingerprint comparisons, upload known test photos and check logs in the API service.

## Running Pi Client

To run the Raspberry Pi client, you need to run the client

```sh
# You may need sudo dependent on pi config.
python3 client/main.py
```

It must be a Raspberry Pi 5 and you should have your device (solenoid valve) using GPIO pin 18. See [main.py](client/main.py) for the specific PI configuration that was run for the demonstration. See the README for the cloud demo link and additional context.

## Links
- README: ../README.md (contains an updated one-line project summary and a cloud demo link)
- API source: api/main.py
- Fingerprint utilities: api/src/password.py
- UI entry: ui/app/page.tsx
- Pi client: client/main.py

If further help is needed, open an issue in the repository with reproduction steps and logs.
