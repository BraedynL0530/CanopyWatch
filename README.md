# CanopyWatch

CanopyWatch is an experimental forest-canopy monitoring project focused on parts of the Brazilian Amazon. It compares satellite imagery over time, flags possible canopy loss, and brings the image evidence and permit context together in a dashboard for investigation. Its goal is to help prioritize areas for human review, not to make authoritative legal findings.

## How the project works

The model was developed in a Jupyter notebook included at `backend/ai/models/deforestation.ipynb`, and its trained weights are stored in `backend/ai/models/canopywatch_v1.pth`. At runtime, the pipeline uses Google Earth Engine to build before-and-after Sentinel-2 composites for configured regions in Pará and Acre. It checks vegetation-index change, then applies a PyTorch pixel-segmentation model to estimate canopy loss and save imagery and a mask.

Celery queues the satellite-processing work through Redis. FastAPI serves scan results and image artifacts, while a Groq-hosted language model combines detection details with locally indexed SINAFLOR permit records to produce a triage status and explanation. The React dashboard displays the scans, imagery, map locations, and reasoning. Docker Compose runs the services together, with Nginx routing browser and API traffic.

## Technology

- **Backend and processing:** Python, FastAPI, Celery, Redis, PyTorch, Rasterio, NumPy, SciPy, Google Earth Engine
- **Permit context and reasoning:** SINAFLOR public data, SQLite, Groq API
- **Dashboard:** React, Vite, Leaflet, Tailwind CSS
- **Local orchestration and routing:** Docker Compose, Nginx

## Run locally

### Requirements

- Docker Engine and the Docker Compose plugin
- A Google Earth Engine-enabled Google Cloud project and service-account JSON key
- A Groq API key

The model weights are included in the repository. Earth Engine credentials and API keys are not; keep them local and never commit them.

### Configure and start

1. Clone the repository and enter it:

   ```bash
   git clone https://github.com/BraedynL0530/CanopyWatch.git
   cd CanopyWatch
   ```

2. Create the local environment file:

   ```bash
   cp example.env .env
   ```

3. Edit `.env` with your Earth Engine service-account email, project ID, and Groq API key. Set `MODEL_PATH` to `/app/ai/models/canopywatch_v1.pth`. Set `KEY_FILE_PATH` to the path of your key **inside the worker container**.

   The current Compose configuration expects the key file at `backend/canopywatch-501723-a043d6a0ac0b.json` on your machine and mounts it at `/app/canopywatch-501723-a043d6a0ac0b.json`. Either use that local path and set `KEY_FILE_PATH` to the container path, or update the worker's bind mount in `docker-compose.yml` to match your key file. Do not add the key to Git.

4. Build and start the services:

   ```bash
   docker compose up --build
   ```

   Open the dashboard at <http://localhost>. The frontend is also exposed directly at <http://localhost:3000>, and the API at <http://localhost:8000>.

5. (Optional) Download and index the public SINAFLOR permit data into the shared artifacts volume:

   ```bash
   docker compose exec worker python backend/setup_sinaflor.py
   ```

   This requires network access. Set `SINAFLOR_RESOURCE_ID` in `.env` if needed for your configuration.

Stop the stack with `Ctrl+C`, or run `docker compose down` in another terminal.

## Current scope and limitations

The scheduled Celery Beat jobs scan the configured Pará and Acre regions every five days. The dashboard's **Scan** control is currently a visual placeholder; it does not enqueue a scan. The API's `GET /api/historic-scans` endpoint queues the bundled historical comparison job.

Detection and permit matching are experimental and may be incomplete or wrong. A status such as **Illegal Logging** is a model-generated triage signal, not a confirmed finding; review the source imagery and relevant records before drawing conclusions. The project currently covers a small set of configured Brazilian regions rather than global monitoring.
