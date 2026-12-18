# This project has moved

AV Switch Management System now lives at **[github.com/andy-d-70/AVSMS](https://github.com/andy-d-70/AVSMS)**.

## Existing installation?

An older installer cannot find the new address by itself. Once, by hand:

```
sudo git -C /opt/switch-overview remote set-url origin https://github.com/andy-d-70/AVSMS.git
sudo /opt/switch-overview/install.sh
```

The installer asks before it replaces the installed files; data and settings are not touched.
Already on 0.2.4? Nothing newer is offered until the next release; choose `d` for the development version.
