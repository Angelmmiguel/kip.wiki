# Installation

You can install Kip in different ways. The easiest way is with `docker-compose`, but you can install it in a custom server

## Docker compose

To run Kip with [docker](https://docker.com/) follow it's [installation guide](https://docs.docker.com/engine/installation/) to get `docker-engine` and `docker-compose`. After install docker tools, run next commands in a terminal:

```bash
# Clone the project
git clone https://github.com/Angelmmiguel/kip.git
cd kip
# Create secrets file. You can skip this command if you create config/secrets.env
# with the following format:
#
# # Content of config/secrets.env
# SECRET_KEY_BASE=$string
# # Where $string is an alphanumeric lowercase random string with 128 characters.
#
echo "SECRET_KEY_BASE=$(cat /dev/urandom | env LC_CTYPE=C tr -dc 'a-z0-9' | fold -w 128 | head -n 1)" >> config/secrets.env
# Run with docker compose
docker-compose up
```

Go to `http://localhost:3000` and start to write your articles :).

If you stop the services with `docker-compose stop` you can start them after with `docker-compose start` and restore all articles.

### Update web

To update the web go to the `kip` folder and run the following command:

```bash
./scripts/docker_update.sh
```

## Linux

### NGINX + Ubuntu server

TODO: Write this guide...