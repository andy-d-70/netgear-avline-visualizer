# This project has moved

AV Switch Management System now lives at **[github.com/andy-d-70/AVSMS](https://github.com/andy-d-70/AVSMS)**.

## Existing installation?

The installer cannot find the new address or move to the new history by itself. Once, by hand:

```
sudo git -C /opt/switch-overview remote set-url origin https://github.com/andy-d-70/AVSMS.git
sudo git -C /opt/switch-overview fetch --force --tags origin
sudo git -C /opt/switch-overview reset --hard v0.2.4-beta
sudo /opt/switch-overview/install.sh
```

`reset --hard` replaces the program files and drops changes made to them by hand (check first with
`sudo git -C /opt/switch-overview status --short`). Configuration, users and data stay. The history was rewritten,
so the installer cannot do this step itself. Running the development version? Use `origin/main` instead of
`v0.2.4-beta`. Otherwise `d` in the installer takes the development version.
