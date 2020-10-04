# Setup

Clone the repository.
```bash
cd ~
git clone https://github.com/sinus-x/rubbergoddess.git
# OR
git clone git@github.com:sinus-x/rubbergoddess.git
```

You'll probably want to use the supported version, eg. the newest tag. Next steps apply to upgrading, too.
```bash
# download all remote information
git fetch
```

You need to configure the bot in order for it to start. Most of the cogs have `config.default.hjson` file: open it to see its values and then create your `config.hjson` in the same directory and fill required values. The same applies to `text.default.hjson`, but you shouldn't need to do that in order to get the bot running.

There is also one general config in `config/config.default.hjson`. The most importatnt entry is the `token`, which you need to get from [Developers](https://discord.com/developers). When creating the bot, make sure you enable the **Server members intent**.

---

There are two ways of hosting the bot: as a docker container or as a standalone service. Both have their pros and cons; read below and decide what suits you better.

## Docker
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

## Standalone
Install the required programs and python modules:
```bash
sudo apt install git python3 python3-dev python3-pip postgresql postgresql-contrib libpq-dev
pip3 install -r requirements.txt
```

_Note: **Warden** extension requires additional libraries for image manipulation._

Set up the postgres
```bash
su - postgres
createuser --pwprompt rubbergoddess # password: rubbergoddess
psql -c "CREATE DATABASE rubbergoddess;"
exit
```

It should be possible to run the bot with sqlite3 database; this option is not tested.

Run the bot as any other python script:
```bash
python3 rubbergoddess.py
```

You do not want to run bot like that; see [Hosting][hosting] section.

[hosting]: https://github.com/sinus-x/rubbergoddess/wiki/3-hosting
