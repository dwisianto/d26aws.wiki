

```
- /etc/systemd/system
- systemctl daemon-reload
- systemctl enable name
systemctl start name
systemctl stop name
```

### ~/.bashYY.d.sys/djYYYY.service.sh

```
#!/usr/bin/bash
cd /working/dir && /acd/env/bin/python /working/dir/manage.py runserver 0.0.0.0:8888
```

### ~/.bashYY.d.sys/djYYYY.service

```
[Unit]
Description=djYYYY
After=network.target

[Service]
Type=simple
User=ec2-user
ExecStart=/home/name/dir/djYYYY.service.sh
Restart=on-failure

[Install]
WantedBy=multi-user.target
```