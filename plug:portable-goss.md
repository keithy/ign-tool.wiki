This installation provides a server via an attachable portable service using a [portable_goss chroot environment](https://github.com/keithy/portable_goss) around goss. 

```env
#Default
#GOSS_UNITS_ENABLE=goss-serve.service
GOSS_UNITS_ENABLE=goss.socket
```

```yaml
storage.files[+]:
    path: /etc/goss/portable.conf
    mode: 0644
    contents: 
        inline: |
            UNITS_ENABLE=${GOSS_UNITS_ENABLE}
            UNITS_START=${GOSS_UNITS_ENABLE}

storage.files[+]:
    path: /opt/inbox/trusted/root/goss_v0.3.tar.gz
    mode: 0644
    contents:
        source: https://github.com/keithy/portable_goss/archive/goss_v0.3-fedora31-x86_64.tar.gz
        verification:
            hash: sha512-c05583bb67bee7f121070231816505c2bda966f7baf4c3f709f058a75dc0e309e5495c7a9d11d49114aaa9f1d2aea1ace37f6abb79c5a1ccd6f666aa9ed158ff

```