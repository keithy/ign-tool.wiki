## Install rpms using ostree overlays

This **plug** installs the overlays listed in the environment variable OSTREE_OVERLAY.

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