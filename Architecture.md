**Under the hood**
* **Celery** - [Celery](http://www.celeryproject.org/) is used to execute your commands asynchronously 
* **Redis** - Celery submits tasks to, and pulls tasks from, a local instance of Redis (binds to localhost)
* **Amass/Sublist3r** : celerystalk's subdomain command uses amass and Sublist3r to find subdomains
* **Aquatone** celerystalk's screenshots command uses aquatone to take *screenshots of every url identified* using any scanner tool
* **SQLite** is used to persist data and manage workspaces

**Basic Workflow**
1) celerystalk reads your config file
1) Celery starts a local *worker* which spawns 6 worker *processes* by default (runs 6 concurrent commands)
1) celerystalk reads the scan files and creates a celery task for each command it will run against each service. These tasks are sent to Redis
1) The Celery worker pulls the tasks from Redis and executes the commands you specified in your config file
1) Output is saved to your output directory, but the lots of other good info is saved to the SQLite database locally
