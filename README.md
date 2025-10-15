# Development

### Initial Setup

-   Clone the repository.
    -   Preferably it should be cloned from its [canonical location](https://bitbucket.org/bibleproject/arc-api/src/master/).
-   Create a virtual environment for the repository by executing:
    -   `virtualenv -p python3.8 ~/.virtualenv/VENV_NAME`
-   Copy `.env.example` to `.env` and configure the variables appropriately.

### Running The Project

The ARC project can be run in a number of ways, depending on need.

**Manual Setup For Backend Development**

-   Activate the virtual environment by executing:
    -   `source ~/.virtualenv/VENV_NAME/bin/activate`
-   Install any new or updated dependencies by executing:
    -   `pip3 install -r requirements.txt --extra-index-url='https://USERNAME:PASSWORD@pypi.bibleproject.com/'`
    -   Contact [BibleProject Tech Support](mailto:technology@bibleproject.com?subject=pypi credendials request) for Pypi credentials.
-   Run any new or updated database migrations by executing:
    -   `./manage migrate`
-   Create a superuser if necessary by executing:
    -   `./manage createsuperuser`
-   Sync database defaults
    -   `./manage sync_asset_defaults`
-   Optional: Sync our database with v1 ARC
    -   `./manage populate_test_database`
    -   `./manage sync_nodes_with_v1`
-   Optional: Sync our database with October (for backfilling Video Series)
    -   `./manage sync_nodes_with_october`
-   Optional: Populate default translation items (for demo)
    -   `./manage populate_translation_defaults.py`
-   Sync our signals (updates paths, positions, etc)
    -   `./manage resave_nodes`
-   Run the development server by executing:
    -   `./manage runserver`
    -   Optionally, run the server accessibly by executing:
        -   `./manage runserver 0.0.0.0:8000`

**Running via docker-compose**

-   Install Docker and docker-compose.
-   Run the ARC backend service by executing:
    -   `docker-compose -f docker/docker-compose.yml up --build arc`

**Running via Docker**

-   Install Docker
-   Run the ARC backend service by executing:
    -   `docker run -it -p 8000:80 $(docker build -q .)`
    -   `docker run -it -p 80:80 tbptech/arc-api:dev-latest`

**Running the Worker**

-   `cd src`
-   `celery -A arc worker -l INFO`
    -   For single-thread workers append `--pool=gevent --concurrency=1`

# Deployment

The project is deployed via Rancher.

To deploy a new environment:

-   Access `rancher.bibleproject.com`
-   Create a project on the relevant node
-   In the project view, click "Import YAML"
-   Copy the contents of `docker/rancher-workload.yaml` into the textbox, edit values as needed, and submit

To deploy an update to the environment:

-   Access `rancher.bibleproject.com`
-   Access the project on the relevant node
-   Access the relevant workload (most likely `arc-api` and `arc-worker`)
-   Edit and save (changing image if needed)

# Resources

-   [Prototype ARC Repo](https://bitbucket.org/bibleproject/arc/src/master/) - A good resource for previosu business logic and setup instructions.
-   [Environment Variables](docs/ENVIRONMENT.md) - A dictionary of available environment variables
-   [Build Pipelines](docs/PIPELINES.md) - Details how software builds are generated
-   [Standards & Practices](docs/STANDARDS.md) - Details code and procedure standards for the ARC repo
-   [Unit Testing](docs/TESTING.md) - Details instructions for setting up unit tests
-   [Serverless Deployments](docs/SERVERLESS.md) - Instructions for deploying serverless.
# nextbible
# nextbible
