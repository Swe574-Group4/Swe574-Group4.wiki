## Local Deployment

### Pre-requisites
- Install Docker on your local machine.
- Install pgAdmin on your local machine.
- Clone the project repository.

### Installation
- Go to the root directory where docker-compose.yaml file exists.
- Run the command `docker-compose up`.
- For Windows, run the command `docker ps | findstr "swe574"` to list running app containers.
- For Linux, run `docker ps | grep -i swe574`.
- If everything is fine, go to `http://127.0.0.1:8000/` and you will reach to the application.

### Population Articles
1. Connect to application container: `docker exec -it swe574-group4_promed_1 bash`.
2. Open shell: `python manage.py shell`. After this step, all commands should run in python shell.
3. Import required application libraries.
```
from medicles.models import Article
from medicles import services
```
4. Create object: `db = services`.
5. Populate article with **create_db()** function. \
*First arg:* Subject of the articles. \
*Second arg:* Total articles that will be populated. \
*Third arg:* Iteration of articles. It should not be more that 450. 
```
db.create_db('stress disorder',400,100)
```

### Search Vectorization

