---
id: eurooffice
title: How to install EuroOffice Documentserver?
sidebar_label: EuroOffice
---

EuroOffice Documentserver is a Nextcloud integration that features real-time CO-editing of Office files in your Nextcloud in the Browser. It is a fork of OnlyOffice and replaces it in this guide. Although Collabora Online is also an option, EuroOffice is recommended because it features a UI similar to Microsoft Office and has better compatibility with Microsoft Office files. It also doesn't need as much ressources as Collabora Online.

### Preparation
1. Create a subdomain like `office.yourdomain.com` and edit the DNS settings for this subdomain to point to your Nextcloud Domain. ([instructions](./subdomain-cname))
1. Your server needs to have at least **2 GB RAM** and **2 CPU cores**

### Installation
1. Run over CLI:
    ```shell
    sudo bash /var/scripts/menu.sh
    ```
1. Choose `Additional Apps` -> `Documentserver` -> `EuroOffice (Docker)`
1. Choose to install `EuroOffice (Docker)`
1. Type in the **subdomain** that you've created and that points to your Nextcloud domain like `office.yourdomain.com` and confirm it
1. Wait until everything is installed and it reports a successful installation (it can take a few more minutes until the Documentserver has started)

Now, you should be able to create, open and edit Office files in Nextcloud in the Browser using EuroOffice!

:::info
You should open `https://yourdomain.com/settings/admin/eurooffice` with your Nextcloud admin account to adjust some EuroOffice settings. E.g. it is recommended to enable the option to `Keep intermediate versions when editing` but also you can choose to make EuroOffice the default for many file extensions and more.
:::

:::note Switch from OnlyOffice to EuroOffice
If you've installed OnlyOffice by following an older version of this guide, it will continue to work and get updates. If you want to switch to EuroOffice, follow the installation steps above and choose to **reinstall**. This removes OnlyOffice including its settings and installs EuroOffice afterwards. You can use the same subdomain again.
:::
