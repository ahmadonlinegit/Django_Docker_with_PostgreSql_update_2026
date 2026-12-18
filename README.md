# Django + PostgreSQL + Docker (updated)

This development template uses:
- Python 3.14
- Django 6.1.4
- PostgreSQL 18
- Psycopg 3.3.10
- Docker Compose

## Run the project

1. Install and start Docker Desktop.
2. Open a terminal in this project folder.
3. Build and start the services:

   ```bash
   docker compose up --build
   ```

4. Open http://127.0.0.1:9000

The host port is `9000` and the Django container port is `8000`.
If Windows reserves port 9000 on your machine, change only the left
side of `9000:8000` in `docker-compose.yml` to another free, non-excluded port.

## Django commands

Run Django commands inside the web container, so packages do not need
to be installed in PyCharm's local Python environment:

```bash
docker compose exec web python manage.py migrate
docker compose exec web python manage.py createsuperuser
docker compose exec web python manage.py check
```

Install another Python package inside the container:

```bash
docker compose exec web pip install package-name
```

Then add the package (and its pinned version) to `requirements.txt`,
and rebuild:

```bash
docker compose up --build
```

## Stop services

```bash
docker compose down
```

Database data is stored in the named Docker volume `postgres_data` and
remains when containers are stopped or removed. To delete the database
data too (irreversible):

```bash
docker compose down -v
```

## PyCharm

You do not need to install Django or psycopg into the local PyCharm
interpreter to run the application through Docker. Open the project in
PyCharm and use the Docker Compose service `web` as the interpreter/run
environment if your PyCharm edition supports Docker interpreters.
