# Overview
The project is designed to be as low cost as possible, yet horizontally scalable and infrastructure agnostic. Therefore it is comprised of containerized microservices. 
The sync communication between the services is Restful API. Async pipelines and communication, for the AI sub-system, will be based on messaging system (like AWS's SQS, GCP's Pub/Sub or other message broker system like RabbitMQ).

# System Archtecture
## Basic System Diagram
`<object data="/static/img/Infograph%20-%20System%20Design.svg" class="img-fluid" style="background-color: white"></object>`
## Self Developed Components
1. Nginx - Encrypts all the communication between the components and the users. In the future we will consider to encrypt all communications between the components.
1. [Authentication Service](https://github.com/ozRnDs/shkedia-photo-auth-service) - FastAPI component that handles the user authentication for the entire syste. Communicates with the Postgres DB (Authentication tables only)
1. [Media Repo Service](https://github.com/ozRnDs/shkedia-photo-media-repo-service) - FastAPI component that connects the system to the storage
1. [Media DB Service](https://github.com/ozRnDs/shkedia-photo-media-db-service) - FastAPI component that connects the system to the media's database (Postgres in this case)
1. [Gallery Service](https://github.com/ozRnDs/shkedia-photo-gallery-backend) - Django component that serves the WebApp Gallery, Incharge of decrypting the data before serving it.
1. [Upload Service](https://github.com/ozRnDs/shkedia-photo-upload-service) - FastAPI component that serves the Upload process, Encrypting the data and sending it to the repo service and the media db service.

## Sass Services - Hosted and managed by the cloud
1. Storage System - AWS s3
1. DB System - AWS RDS - Postgres