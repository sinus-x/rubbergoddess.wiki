The `resources` folder has the files neccesary for running the bot as a service. The setup is different for Docker and standalone hosting.

# Docker
Because of `systemctl` printouts in the Admin cog, we need two services: one for the bot itself, other to launch mirroring scripts, that read systemctl or cron log files and copy them into the container, where the bot can read them.
```bash
cp resources/systemd.docker.service        /etc/systemd/system/rubbergoddess.service
cp resources/systemd.docker-bot.service    /etc/systemd/system/rubbergoddess-bot.service
cp resources/systemd.docker-mirror.service /etc/systemd/system/rubbergoddess-mirror.service
systemctl daemon-reload
systemctl enable rubbergoddess rubbergoddess-bot rubbergoddess-mirror
systemctl start rubbergoddess
```

# Standalone
Without any containers, we can read the system logs directly (see previous chapters on preparing the system).
```bash
cp resources/systemd.standalone.service /etc/systemd/system/rubbergoddess.service
systemctl daemon-reload
systemctl enable rubbergoddess
systemctl start rubbergoddess
```
