<span style="color: red">
## !!! This documentation is outdated. New version [here](https://docs.subzero.cloud).
</span>

### Docker
Install [Docker](https://www.docker.com/community-edition) for you platform.

### Git Repo
Clone the repo and launch the app:

```bash
mkdir example-api && cd example-api
git clone https://github.com/subzerocloud/postgrest-starter-kit.git .
git remote rename origin upstream && git branch --unset-upstream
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
docker pull subzerocloud/subzero-cli-tools
npm install -g subzero-cli
```

In the root folder of your project run the command
```
subzero dashboard
```

You should see a screen like this (From now on, we'll always have this running when iterating on our project)
![subzero-cli](https://github.com/subzerocloud/subzero-cli/blob/master/screenshot.png?raw=true "subzero-cli")

