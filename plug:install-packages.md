## Packages and Portable Containers

This **unit** finds all tarballs placed by **ignition** in the `/opt/inbox` directory and 
feeds them to an installer script `coreos-install-pkg.sh` (see below)

The installer script uncompresses the tarball to /usr/local/lib/<PKG>

It looks to run `pkg/scripts/install.sh`
It installs `pkg/pkg-release` in `/etc/<PKG_NAME>` if it does not exist. This allows pkg-release to be overriden by providing the file directly via ignition (see [portable-goss](https://github.com/keithy/ign-tool/wiki/plug:portable-goss)) for an example)

(todo: rename pkg-release to portable-release) ?

```yaml
systemd.units[+]:
    name: install-pkgs.service
    enabled: true
    contents: |
        [Unit]
        Description=Install Packages & Attach Portable Services
        ConditionFirstBoot=yes
        After=network-online.target
        Before=boot-complete.target
      
        [Service]
        Type=oneshot
        ExecStartPre=setenforce Permissive
        ExecStart=-find /opt/inbox -mindepth 3 -maxdepth 3 -name "*.tar.[xg]z" \
                  -exec sh /usr/local/libexec/coreos-install-pkg.sh {} \;
        [Install]
        RequiredBy=boot-complete.target
```
This installer script unpacks the tarball and treats it as either

* A Portable Service - attached, enabled and started (under the specified security profile)
* A Package - installed (./pkg/install.sh is run under a specified user account)
* or both

```yaml
storage.files[+]:
    path: /usr/local/libexec/coreos-install-pkg.sh
    mode: 0755
    user:
        id: 0
    group:
        id: 0
    contents:
        inline: |
            PACKAGES="/usr/local/lib"
            TAR_PATH="$1"
            IFS=/ read -r a b c PROFILE USER ARCHIVE <<< "$TAR_PATH"
            PKG="${ARCHIVE%.tar.[xg]z}"
            PKG_NAME="${PKG%_*}"
            EXTN="${ARCHIVE##*.}"
            mkdir -p "$PACKAGES/$PKG"
            [[ "$EXTN" == "gz" ]] && options="xvfz"
            [[ "$EXTN" == "xz" ]] && options="xvfJ"
            tar $options "$TAR_PATH" --strip-components 1 -C $PACKAGES/$PKG && \
               ln -s "$PKG" "$PACKAGES/$PKG_NAME"
            INSTALL_SH="$PACKAGES/$PKG/pkg/scripts/install.sh"
            [[ -f "$INSTALL_SH" ]] && su -m "$USER" "$INSTALL_SH" "$PACKAGES/$PKG_NAME"
            INSTALL_SH="${TAR_PATH%.tar.[xg]z}.install.sh"
            [[ -f "$INSTALL_SH" ]] && su -m "$USER" "$INSTALL_SH" "$PACKAGES/$PKG_NAME"
            mkdir -p "/etc/$PKG_NAME"
            META="/etc/$PKG_NAME/pkg-release"
            [[ ! -f "$META" ]] && cp "$PACKAGES/$PKG/pkg/pkg-release" "$META" || true
            if [[ -f "$META" ]]; then
              portablectl attach --no-reload --copy=symlink "--profile=$PROFILE" "$PACKAGES/$PKG" || true
              systemctl enable $(grep "^UNITS_ENABLE=" "$META" | cut -d '=' -f2) || true
              systemctl start $(grep "^UNITS_START=" "$META" | cut -d '=' -f2) || true
            fi
            echo "Finished installing $PACKAGES/$PKG"
```