This installation provides a server via an attachable portable service.
```yaml
storage.files[+]:
    path: /opt/inbox/trusted/root/goss_v0.3.tar.gz
    mode: 0644
    contents:
        source: https://github.com/keithy/portable_goss/archive/goss_v0.3-fedora31-x86_64.tar.gz
            verification:
                hash: sha512-7be68a015957058b67c0af2b3d5ff0da92d4095a29d7634512e8616594bde2f2748ac3eca1bda0b68d4c028ca7d80ffd47e8216870f36dcafd3e9103a154d021
```