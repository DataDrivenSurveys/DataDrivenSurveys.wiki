## Introduction

The DataDrivenSurveys project is deployed using Docker.

It comes with configurations for two types of deployment:

1. [Development](https://github.com/DataDrivenSurveys/DataDrivenSurveys/wiki/Deploying-DDS#development-deployment)
2. [Production](https://github.com/DataDrivenSurveys/DataDrivenSurveys/wiki/Deploying-DDS#production-deployment)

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

2. [Optional] If you want override any of the default production variables, create a `.env.deveploment` file in `ddsurveys/`:

```bash
touch ddsurveys/.env.development.local
```

Then you can override any of the values set in `ddsurveys/.env.development` by redeclaring them in `ddsurveys/.env.development.local`.
**Do not** add your `.env.*.local` files to git!

3. Build the docker containers and run them:

```bash
docker-compose -f docker-compose.dev.yml up --build
```

After they are built and run, you can stop the docker by pressing `Ctrl+C` in your terminal.
They can then be started via the Docker GUI or via the terminal.


## Production Deployment
