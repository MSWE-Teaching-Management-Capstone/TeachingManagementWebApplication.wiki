# How to Dockerize Flask Web App

Currently, we wrapped our Flask application and run it by Docker container under `docker` branch. If you want to run the app using Docker, please checkout out this feature branch.

```shell
git checkout docker
```

With Docker, developers don't need to worry about different OS systems, or various Python versions. All we need to do is install Docker and run Docker, so the development environment will be all set.

## Preface

While we aim to wrap our Flask application by running the Docker container, we currently miss the steps of initializing the local SQLite database. To solve this problem, we still need to follow the [README](https://github.com/MSWE-Teaching-Management-Capstone/TeachingManagementWebApplication#project-setup) to create SQLite database by the command `flask init-db`. This means that you still need to run steps 1 - 6. Once you initialize the database, it's good to run Docker.

## Docker Desktop

Please make sure you have installed Docker locally. If not, we recommend you install [Docker Desktop](https://www.docker.com/products/docker-desktop/) since it has an easy interface to manage Docker environments.

## Docker Image

Under the directory where `Dockerfile` is, run the following command to build the Docker image called `uciapp`.

## Docker Container

Once you build the image successfully, you are ready to run this container. We use `--volumn` (-v) to mount and share management_app and sqlite instance database between our host machine and Docker container, so it is a real-time change.

```shell
docker run -p 5000:5000 -v $(pwd)/management_app:/app/management_app -v $(pwd)/instance:/app/instance uciapp
```

While running Docker container, you still can check logs and server status in the terminal, or tables in the SQLite database.

## Troubleshooting

If you are using MacOS and run into a port 5000 issue, you may see the error message saying that this process has already been used. This is because the process running on this port turns out to be an AirPlay server. You can deactivate it in System Preferences › Sharing and uncheck AirPlay Receiver to release port 5000. After that, build a new image and run the container again.

## Next Steps
1. Solve the database initialization issue.
2. Deploy the Docker image to Docker Hub, so it is available for continuous deployment (CD) in the future.