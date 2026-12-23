---
id: active-users
title: "Active users"
slug: /instrumentation/mobile/newrelic/active-users
sidebar_position: 8
---

**Mobile → Active Users** shows daily (last 24 hours), weekly (last 7 days) and monthly (last 30 days) active users, and the active users of each of the last 30 days. It does not need the IP geolocation database.

![The Active Users tab: daily, weekly and monthly active users, and a bar chart of active users per day](/img/mobile/active-users.png)

A user is counted by the id that the app sets with `setUserId()`, so the same user on two devices counts once. A device on which no user id was set counts as one user. Use the **Version** filter to count the users of one app version.

:::info
The counts come from logs, which CubeAPM keeps for 24 hours by default. For weekly and monthly numbers, keep them for 30 days with `logs.retention=720h`.
:::

To keep other logs for a shorter time, set `retention.config-file` to `/etc/cubeapm/retention.yml` (or any other path) and add this to the file. See [Retention](../../../logs/retention.md).

```yaml
logs:
  express:
    # all logs other than browser page views and mobile data
    - streams: '{event.domain!~"mobile|browser.page_view"}'
      retention: 24h
```
