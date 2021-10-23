## Local Deployment

### Pre-requisites
- Install Docker on your local machine.
- Clone the project repository.

### Installation
- Go to the root directory where docker-compose.yaml file exists.
- Run the command `docker-compose up`.
- For Windows, run the command `docker ps | findstr "swe574"` to list running app containers.
- For Linux, run `docker ps | grep -i swe574`.
- If everything is fine, go to `http://127.0.0.1:8000/` and you will reach to the application.

