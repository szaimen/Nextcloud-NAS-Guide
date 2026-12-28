---
id: cookielifetime
title: How to configure the CookieLifetime?
sidebar_label: CookieLifetime
---

By changing this value, you can configure after how much time any user will forcefully get logged out from a browser session. 

Since you most likely don't want to log into Nextcloud on your devices again every half an hour, it is recommended to change it to a higher value.
1. Run over CLI:
    ```shell
    sudo bash /var/scripts/menu.sh
    ```
1. Choose `Nextcloud Configuration` -> `CookieLifetime`
1. Select `259200s 3 days` (3 days are recommended and should be enough)
1. When asked if you also want to log out browsers where Nextcloud is open but not used, choose `No` (recommended)<br/>
(If you choose `Yes`, `Remember me` can't be used and your users have to log in again every time after they closed their browser.)

Now your users should no longer get logged out in browsers after half an hour.

:::note
If you've configured the CookieLifetime before the end of December 2026, you should run through these steps again, since older versions of the script didn't apply the chosen time correctly.
:::
