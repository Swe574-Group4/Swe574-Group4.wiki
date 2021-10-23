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
2. Open shell: `python manage.py shell`. After this step, all commands should run in a python shell.
3. Import required application libraries.
```
from medicles.models import Article
from medicles import services
```
4. Create object: `db = services`.
5. Populate article with **create_db()** function. \
*First arg:* Subject of the articles. \
*Second arg:* Total articles that will be populated. \
*Third arg:* Iteration of articles. It should not be more than 450. 
```
db.create_db('covid-19',400,100)
```

### Search Vectorization
1. Connect to your local Postgres database.
2. Run the below query to check the articles are inserted or not.
```
SELECT * FROM public.medicles_article
ORDER BY article_id
``` 
3. Run the below query to create a search vector.
```
UPDATE medicles_article SET  
    search_vector = x.search_vector
FROM (  
    SELECT article_id,
           setweight(to_tsvector('english', COALESCE(article_abstract,'')), 'A') ||
           setweight(to_tsvector('english', COALESCE(keyword_list,'')), 'B')
           AS search_vector
     FROM medicles_article
) AS x
WHERE x.article_id = medicles_article.article_id;  
```
4. Go back to the application and search for *covid*. You will get your articles.