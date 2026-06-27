# Python Flask Template

Production-oriented Flask starter for Adios.

## Configuration

* **Runtime:** `python@3.13`
* **Build:** Installs dependencies from `requirements.txt`
* **Start:** Runs Gunicorn and binds to `${PORT:-8080}`

## Notes

* The WSGI app entrypoint is `app:app`
* Worker count and worker class can be adjusted with `GUNICORN_WORKERS` and `GUNICORN_WORKER_CLASS`
