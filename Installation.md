### Docker
Install [Docker](https://www.docker.com/community-edition) for you platform.

### Git Repo
Clone the repo and launch the app:

```bash
git clone --single-branch https://github.com/subzerocloud/postgrest-starter-kit example-api
cd example-api                  # Change the current directory to the newly created one
docker-compose up -d            # Launch Docker containers
```

The API server will become available at [http://localhost:8080/rest](http://localhost:8080/rest).

Try a simple request

```bash
curl http://localhost:8080/rest/todos?select=id,todo
```

### subzero-cli
Install `subzero-cli` by running
```sh
npm install -g subzero-cli
```
*Note: `subzero-cli` has a few depenencies needed by the `migrations` subcommand but we can skip them for now since we will not be using it.
You can check the [install instructions](https://github.com/subzerocloud/subzero-cli#install) on how to install those depenencies*

In the root folder of your project run the command
```
subzero dashboard
```

You should see a screen like this (From now on, we'll always have this running when iterating on our project)
![subzero-cli](https://github.com/subzerocloud/subzero-cli/blob/master/screenshot.png?raw=true "subzero-cli")

