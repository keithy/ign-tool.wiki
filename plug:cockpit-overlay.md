## Install https://cockpit-project.org - systems management web-gui 

> The easy-to-use, integrated, glanceable, and open web-based interface for your servers

This **plug** installs cockpit according to https://hub.docker.com/r/cockpit/ws

Environment variables set in file: `cockpit-overlay.env`
```env
COCKPIT_EXTENSIONS=cockpit-kdump cockpit-networkmanager
PASSWORD_ENABLED_USERS=core Address 192.168.1.0/24
PASSWORD_ENABLED_GROUPS=cockpit Address 192.168.1.0/24
```

## Notes:

Risk: future server updates are unlikely to have been tested with this combination of packages.
Dependencies: [plug:enable-sshd-dropins](https://github.com/keithy/ign-tool/wiki/plug:enable-sshd-dropins)

### The Plug:
```yaml
systemd.units[+]:
    name: install-cockpit-overlay.service
    enabled: true
    contents: |
        [Unit]
        Description=Install Cockpit Overlay
        ConditionFirstBoot=yes
        Wants=network-online.target
        After=network-online.target
        After=multi-user.target
        [Service]
        Type=oneshot
        ExecStart=rpm-ostree install cockpit-system cockpit-ostree cockpit-podman ${COCKPIT_EXTENSIONS}
        [Install]
        WantedBy=multi-user.target
        RequiredBy=boot-complete.target

systemd.units[+]:
    name: install-cockpit-service.service
    enabled: true
    contents: |
        [Unit]
        Description=Install-Enable-Start Cockpit Service Unit
        ConditionFileIsExecutable=/usr/bin/cockpit-bridge
        ConditionPathExists=!/etc/systemd/system/cockpit.service
        Wants=network-online.target
        After=network-online.target
        After=multi-user.target
        [Service]
        Type=oneshot
        ExecStart=podman container runlabel INSTALL cockpit/ws cockpit/ws
        ExecStart=systemctl enable cockpit.service
        ExecStartPost=systemctl start cockpit.service
        [Install]
        WantedBy=multi-user.target
        RequiredBy=boot-complete.target

storage.files[+]:
    path: /etc/ssh/sshd_config.d/cockpit_enable_password_access
    mode: 0644
    contents:
        inline: |
            # Added for cockpit
            Match Group ${PASSWORD_ENABLED_GROUPS}
                PasswordAuthentication yes
            Match User ${PASSWORD_ENABLED_USERS}
                PasswordAuthentication yes
```