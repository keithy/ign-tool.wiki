## Install https://cockpit-project.org - systems management web-gui 

> The easy-to-use, integrated, glanceable, and open web-based interface for your servers

This **plug** installs cockpit according to https://hub.docker.com/r/cockpit/ws

Environment variables set in file: `cockpit-overlay.env`
```env
COCKPIT_EXTENSIONS=cockpit-kdump cockpit-networkmanager

```

## Notes:
Adding overlays to rpm-ostree is risky due to the push model used for providing server updates since upstream testing may not have been performed on your specific combination of packages.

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
```