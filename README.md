# Run the application with Docker

This project runs as five containers on one Docker network: a database, three backend services (auth, book, borrow) and the frontend.

## Prerequisites

- Docker installed and running
- Git installed

## 1. Clone the repository

    git clone <YOUR-REPO-URL>
    cd <YOUR-REPO-FOLDER>

## 2. Build the images

    docker build -t dbimage database/
    docker build -t authimage auth/
    docker build -t bookimage book/
    docker build -t borrowimage borrow/
    docker build -t appimage .

## 3. Create the Docker network

All containers use this network so they can reach each other by name.

    docker network create mynet

## 4. Start the containers

Start the database first, then the services, then the frontend.

    docker run -d --name db -p 3306:3306 --network mynet dbimage
    docker run -d --name auth_service -p 5001:5001 --network mynet authimage
    docker run -d --name book_service -p 5002:5002 --network mynet bookimage
    docker run -d --name borrow_service -p 5003:5003 --network mynet borrowimage
    docker run -d --name frontend -p 5000:5000 --network mynet appimage

## 5. Check that everything is running

    docker ps

You should see five containers: `db`, `auth_service`, `book_service`, `borrow_service` and `frontend`.

If a container is missing, read its logs:

    docker logs <container-name>

## 6. Open the application

| Container | URL |
|-----------|-----|
| Frontend | http://localhost:5000 |
| Auth service | http://localhost:5001 |
| Book service | http://localhost:5002 |
| Borrow service | http://localhost:5003 |

On a server, use the server's public IP instead of `localhost`, and open the port in the security group for your own IP only.

## Stop and clean up

    docker rm -f frontend borrow_service book_service auth_service db
    docker network rm mynet

## Ports

| Port | Used by |
|------|---------|
| 3306 | Database |
| 5000 | Frontend |
| 5001 | Auth service |
| 5002 | Book service |
| 5003 | Borrow service |

Do not expose port 3306 to the internet. Remove `-p 3306:3306` if you do not need to reach the database from outside Docker.
