# Hosting

The `resources` folder has the files neccesary for running the bot as a service. The setup is different for Docker and standalone hosting with systemd management, as well as for running without it.

## systemd + Docker
Because of `systemctl` printouts in the Admin cog, we need two services: one for the bot itself, other to launch mirroring scripts, that read systemctl or cron log files and copy them into the container, where the bot can read them.
```bash
cp resources/systemd.docker.service        /etc/systemd/system/rubbergoddess.service
cp resources/systemd.docker-bot.service    /etc/systemd/system/rubbergoddess-bot.service
cp resources/systemd.docker-mirror.service /etc/systemd/system/rubbergoddess-mirror.service
systemctl daemon-reload
systemctl enable rubbergoddess rubbergoddess-bot rubbergoddess-mirror
systemctl start rubbergoddess
```

## Standalone systemd
Without any containers, we can read the system logs directly (see previous chapters on preparing the system).
```bash
cp resources/systemd.standalone.service /etc/systemd/system/rubbergoddess.service
systemctl daemon-reload
systemctl enable rubbergoddess
systemctl start rubbergoddess
```

## Standalone Docker
All you have to do is to execute one `docker-compose` command. 

```bash
docker-compose down && docker-compose up --build
```

See docker aliases in [chapter one][prepare].

## Standalone
If none of options below suits you, you can run the bot directly with `nohup`. `resources/rubbergoddess.sh` is a wrapper for this kind of situation.

Note that this script was once written and has not been tested since.


[prepare]: https://github.com/sinus-x/rubbergoddess/wiki/adding-the-bot/01-prepare
