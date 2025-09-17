# Deploying DDS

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

Required software to deploy/run the project:

- `git`: For code version control. Installation instructions: [https://git-scm.com/downloads](https://git-scm.com/downloads)
- `node`: For working on the `frontend`. Install instructions: [https://nodejs.org/en/download/prebuilt-installer/current](https://nodejs.org/en/download/prebuilt-installer/current)
- `uv`: For python project management of the `ddsurveys` module. Installation instructions: [https://docs.astral.sh/uv/getting-started/installation/](https://docs.astral.sh/uv/getting-started/installation/)
- `docker`: For development and production deployment. Installation instructions: [https://docs.docker.com/engine/install/](https://docs.docker.com/engine/install/)

### Step-by-step instructions

Do the following **after** installing the required software.

1. First you must clone the repository and enter the new directory:

```bash
git clone https://github.com/DataDrivenSurveys/DataDrivenSurveys.git
cd DataDrivenSurveys
```

2. Install the `ddsurveys` dependencies:

```bash
uv sync --all-extras --compile-bytecode
```

3. [Optional] If you want override any of the default development variables, create a `.env.deveploment` file in `ddsurveys/`:

```bash
touch ddsurveys/.env.development.local
```

Then you can override any of the values set in `ddsurveys/.env.development` by redeclaring them in `ddsurveys/.env.development.local`.
**don't** add your `.env.*.local` files to git!

4. Build the docker containers and run them:

```bash
docker compose -f compose.dev.yml up --build -d
```

You can start/stop via the Docker GUI or via the terminal.

---

## Production Deployment

There are two main ways to deploy a production copy of DDS:

1. [Via GitHub actions (more user-friendly)](https://github.com/DataDrivenSurveys/DataDrivenSurveys/wiki/Deploying-DDS/#deployment-via-github)
2. [Manual deployment (more customizable)](https://github.com/DataDrivenSurveys/DataDrivenSurveys/wiki/Deploying-DDS/#manual-deployment)

Ensure that you meet the requirements to be able to deploy your own DDS instance (see: [Deployment Requirements](https://github.com/DataDrivenSurveys/DataDrivenSurveys/wiki/Deploying-DDS/#deployment-requirements)).

### Deployment Requirements

The following are required to be able to deploy DDS:

1. A server (here it's referred to as 'a server' or 'the server' interchangeably).
2. The server must be reachable via SSH.
3. The server must have docker installed and `docker compose` must work.
4. You may need a domain name (for example `www.datadrivensurvey.com`) (using IP addresses will work too, but it may de disconcerting for survey participants).
5. Ports 80 and 443 must be open on the server.
6. (If you made changes/extentsions) Ensure that the frontend can be built without WARNINGS or ERROR. Any warning will result in a step failure. You can see warning in the logs when the app is running in development mode.

### Deployment via GitHub

Deployment via GitHub is done by the [`Deploy to Debian Server (non-parallel)` workflow](https://github.com/DataDrivenSurveys/DataDrivenSurveys/blob/main/.github/workflows/deploy.yaml).

Process overview:

1. To be able to deploy your own copy of DDS you will first need to fork the repository to create your own copy (see: [1. Forking the DataDrivenSurveys Project](https://github.com/DataDrivenSurveys/DataDrivenSurveys/wiki/Deploying-DDS/#1-forking-the-datadrivensurveys-project)).
2. Before running the workflow, several things need to be configured (see: [2. Configuring the Workflow](https://github.com/DataDrivenSurveys/DataDrivenSurveys/wiki/Deploying-DDS/#2-configuring-the-workflow)).
3. After everything has been configured you can run the workflow by following the instructions (see: [3. Running the Workflow](https://github.com/DataDrivenSurveys/DataDrivenSurveys/wiki/Deploying-DDS/#3-running-the-workflow))

#### 1. Forking the DataDrivenSurveys Project

To fork the DataDrivenSurveys project, go to the repository page: <https://github.com/DataDrivenSurveys/DataDrivenSurveys>

Then click on `Fork` (a GitHub account is required to do this).

#### 2. Configuring the Workflow

The workflow deployment configuration is done by setting several GitHub secrets variables.

To set variables open your project fork and go here:

Settings > Secrets and Variables > Click on `Actions`

To add a new secret you can now click on `New repository secret`

Add the following secrets with your own values for each of them (you must use the same case/name for the secrets as were used in this guide):

- `APP_SURVEY_MONKEY_CLIENT_ID`: The Survey Monkey app client ID. Add this only if you want to use Survey Monkey as your survey platform.
- `APP_SURVEY_MONKEY_CLIENT_SECRET`: The Survey Monkey app client secret. Add this only if you want to use Survey Monkey as your survey platform.
- `DATABASE_URL`: Set the URL of the database that will be used. If you aren't using a specific one, then use this default one: `mysql+pymysql://root:root@db:3306/dds`
- `FRONTEND_URL`: This is the URL of your DDS instance. Researchers will go here to configure their DDS survey integrations and participants will be redirected to pages on this URL to take surveys. (for example we use `www.datadrivensurvey.com`)
- `JWT_SECRET_KEY`: The JWT_SECRET_KEY length depends on the algorithm you are using. we're using `HS256` algorithm, the length of the secret key should be 32 bytes. You can generate a secret key using the following command:

```bash
# generate a secret key of length 32 bytes
python -c "import os; import binascii; print(binascii.hexlify(os.urandom(32)))"
```

- `REACT_APP_API_URL`: The domain name or IP address of the server running your DDS instance, with a `/api` added to the end (for example `https://www.datadrivensurvey.com/api`).
- `SERVER_HOST`: The domain name or IP address of the server running your DDS instance.
- `SERVER_USERNAME`: Username to login to the server.
- `SERVER_SSH_KEY`: Private key to login to the server.
- `SERVER_SSH_KEY_PASSPHRASE`: Passphrase for the private key.

##### Generating SSH Key Pair for the Deploy Workflow

To be used by `appleboy/scp-action` to copy the files and run necessary commands (using SSH) on the remote server.

it's recommended to generate the key on your local machine.

Detailed instructions: <https://github.com/appleboy/scp-action#setting-up-a-ssh-key>

To generate a SSH key pair, you can use the following command:

```bash
ssh-keygen -t ed25519 -a 200 -C "no-reply@www.datadrivensurvey.com"
```

Current approach is to use a passphrase for the private key. The passphrase is stored as a secret in the GitHub repository. Please note that other popular SSH-CSP GitHub action, such as `webfactory/ssh-agent`, don't support the passphrase.

The private key content should be stored as a secret "SERVER_SSH_KEY" in the GitHub repository. Make sure to remove any tailing newlines from the private key content.

The public key content is stored in the file "~/.ssh/authorized_keys" on the server.

If you have terminal ssh access you can run this command on your local machine:

```bash
cat .ssh/key_name.pub | ssh admin@www.datadrivensurvey.com 'cat >> .ssh/authorized_keys'
```

#### 3. Running the Workflow

This workflow is started manually by going to:

Opening DataDrivenSurveys repository > Actions > Deploy to Debian server > Run workflow > clicking 'Run workflow'.

### Manual Deployment

The project can be deployed manually by:

1. Cloning the repository to a server.
2. Configuring the firewall to allow HTTP and HTTPS traffic to reach docker.
3. Configuring the `frontend/.production.env.local` and `ddsurveys/.production.env.local` files.
4. Building and running the docker images.

### Deployment via `deploy.sh`

The project deployment can be automated using the `deploy.sh` script.
You need to make a copy of the `.env.deployment` called `.env.deployment.local`:

```sh
cp .env.deployment.local
```

Then you can fill out the values in the `.env.deployment.local` file.
After that run `deploy.sh` using `bash`:

```bash
bash ./deploy.sh
```
