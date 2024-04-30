## Introduction

The DataDrivenSurveys project is deployed using Docker.

It comes with configurations for two types of deployment:

1. [Development](##-Development)
2. [Production](##-Production)

Development deployment is configured with hot-loading, so it would allow you to interact with the live system and see the changes that you're making in real-time.
It only runs locally on your computer.

Production deployment is meant to be used when you want to use the system to power surveys.

## Development Deployment

To deploy DDS for development you need to clone the repository, configure two environment files, build the docker containers and run them.

Required software to deploy:

- git
- docker

### Step-by-step instructions

1. First you must clone the repository and enter the new directory:

```bash
git clone https://github.com/DataDrivenSurveys/DataDrivenSurveys.git
cd DataDrivenSurveys
```

2. Create the required environment file:

```bash
touch ddsurveys/.env.development.local
```

3. Add an alphanumeric string like `abcd0123456789efg` for `JWT_SECRET_KEY` in the `ddsurveys/.env.development.local` file:

```ini
JWT_SECRET_KEY="abcd0123456789"
```

4. Build the docker containers:

```bash
docker-compose -f docker-compose.dev.yml up --build
```


## Production Deployment
