The bot can be hosted as a docker container, or as a standalone service.

# Docker
The Alpine linux docker containers (bot and database) allow running the bot without touching the hosting environment. On the other hand, it is another management layer (in means of increased CPU/RAM usage on Raspberry Pi or more difficult access to the journalctl in the Admin cog).

The first step is installing the docker:
```bash
sudo apt install docker docker-compose
```

It will probably be neccesary to add the user to the Docker group (this will take effect on the next session):
```bash
sudo usermod -aG docker rubbergoddess
```

Build the container:
```bash
docker build .
```

Then you can run the bot with
```bash
docker-compose down && docker-compose up --build
```

To run the bot in the background, add `--detach` parameter.

# Standalone
Install the required programs and python modules:
```bash
sudo apt install git python3 python3-dev python3-pip postgresql postgresql-contrib libpq-dev
pip3 install -r requirements.txt
```

Set up the postgres
```bash
su - postgres
createuser --pwprompt rubbergoddess # password: rubbergoddess
psql -c "CREATE DATABASE rubbergoddess;"
exit
```

Run the bot as any other python script:
```bash
python3 rubbergoddess.py
```

---

When running on the server, you will probably want to use systemd.