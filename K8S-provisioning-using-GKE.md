Here you will get a know how to provision an application hosted into GitHub named app
[GitHub App](https://github.com/kelseyhightower/app)

Deploy and manage Docker Container using kubectl

Break Application into microservices using K8s Deployments and Services

The application follows 12-factor principle.

There are following images
* [Monolith App](https://github.com/kelseyhightower/monolith) - contains hello and auth
* [Auth Docker Image](https://hub.docker.com/r/kelseyhightower/auth)- auth service. generate JWT tokens for authenticated users
* [Hello Service Image](https://hub.docker.com/kelseyhightower/hello)- hello service
* [nginx](https://hub.docker.com/nginx) as frontend for auth and hello services

