---
sidebar_position: 4
slug: /configure/alerting/connect-with-slack
---

# Connect with Slack

CubeAPM supports two ways to integrate Slack - **App Integration** and **Webhooks**. App Integration is the recommended way, as it is easier to use: a single token lets you choose any channel and mention people. However, it supports integration with only one Slack workspace. For integrating with multiple Slack workspaces, or if your organization does not allow the bot scopes required by the app, Webhooks can be used.

## Integrate via Slack App

To enable sending alert notifications to Slack, you need to create an app in your Slack workspace. The following steps guide you through the process:

1. Go to [Slack apps page](https://api.slack.com/apps/) and click on **Create New App** button.

   ![Create New App](/img/configure/alerting/slack/create-an-app.png)

   ![Create New App](/img/configure/alerting/slack/create-new-app.png)

1. Click on **Blank app** option in the popup.

   ![From scratch](/img/configure/alerting/slack/from-scratch.png)

1. On the next screen, fill `CubeAPM` for App Name, select the desired Slack workspace, and then click on **Continue** button.

   ![Select Workspace](/img/configure/alerting/slack/select-workspace.png)

1. On the **What it can do in Slack?** screen, click on **Add Bot Scopes** button.

   ![Add Bot Scopes](/img/configure/alerting/slack/add-bot-scope.png)

1. Search for and add the following scopes under **Bot scopes**:

   ```
   channels:read
   chat:write
   chat:write.public
   groups:read
   users:read
   ```

   Once all the scopes are added, click on **Continue** button.

   ![Added Scopes](/img/configure/alerting/slack/what-it-can-do.png)

1. On the **What it can respond to in Slack?** screen, nothing needs to be added. Click on **Continue** button.

1. On the **Review your app** screen, click on **Create and Install** button.

   ![Review your app](/img/configure/alerting/slack/review-your-app.png)

1. Now look for **OAuth Tokens for Your Workspace** section on the same page, and click on **Install to Workspace** button.

   ![Install to MyWorkspace](/img/configure/alerting/slack/install-workspace.png)

1. Click on **Allow** on the next screen.

   ![Click on Allow](/img/configure/alerting/slack/allow.png)

1. Look for **Bot User OAuth Token** on the subsequent page. The token value starts with `xoxb`. Copy this token value.

   ![Copy Bot User OAuth Token](/img/configure/alerting/slack/oauth-token.png)

1. The above token can be provided to CubeAPM to enable sending alert notifications to Slack (set `alertmanager.oauth.slack.token` property in `/etc/cubeapm/config.properties`, or `configVars.alertmanager.oauth.slack.token` in helm chart values file).

### Update Note

If your CubeAPM Slack app was created before mentions were supported, it may not have the `users:read` scope. The **Mention** field in CubeAPM UI then shows the error *Could not load Slack users: missing_scope*. To fix this:

1. Go to [Slack apps page](https://api.slack.com/apps/), open your CubeAPM app, and go to **OAuth & Permissions**.
1. Under **Bot Token Scopes**, add the `users:read` scope.
1. Click **Reinstall to Workspace** at the top of the page, and then click **Allow**.

The Bot User OAuth Token does not change on reinstall, so CubeAPM's configuration does not need to be updated. Refresh CubeAPM UI to load the users.

## Integrate via Webhooks

To enable sending alert notifications to Slack via Webhooks, you need to create an incoming webhook in your Slack workspace. The following steps guide you through the process:

1. Go to [Slack apps page](https://api.slack.com/apps/) and open an existing app, or create a new app with `CubeAPM` for App Name in the desired Slack workspace. No bot scopes need to be added manually.
1. In the app's settings, go to **Incoming Webhooks** and turn on **Activate Incoming Webhooks**.
1. Click on **Add New Webhook to Workspace** button at the bottom of the page.
1. Select the channel in which you want to receive notifications, and authorize the app. To select a private channel, you must be a member of it.
1. Look for the new entry under **Webhook URLs for Your Workspace**, and copy the URL. It starts with `https://hooks.slack.com/services/`.
1. When creating an alert in CubeAPM, select **Webhook** as the receiver type. Put the copied URL in **Webhook URL** and use payload as defined below.

```
{
  "text":
    {{- $text := "" }}

    {{- if .CommonLabels.severity }}
      {{- $text = printf "[%s] " (.CommonLabels.severity | toUpper) }}
    {{- end }}

    {{- if eq .Status "firing" }}
      {{- $text = printf "%s[FIRING:%d]" $text (.Alerts.Firing | len) }}
    {{- else }}
      {{- $text = printf "%s[%s]" $text (.Status | toUpper) }}
    {{- end }}

    {{- if and .CommonLabels.env (ne .CommonLabels.env "UNSET") }}
      {{- $text = printf "%s %s" $text .CommonLabels.env }}
    {{- end }}

    {{- $text = printf "*%s %s*" $text (or .CommonAnnotations.alertname .CommonLabels.alertname) }}

    {{- range .Alerts }}
      {{- $text = printf "%s\n\n*Status:* %s" $text .Status }}
      {{- range .Labels.SortedPairs }}
        {{- $text = printf "%s\n• %s: %s" $text .Name .Value }}
      {{- end }}
    {{- end }}

    {{- $text = printf "%s\n\n<%s/alerts/%s|View in CubeAPM>" $text .ExternalURL (.GroupLabels.rule_id | urlquery) }}
    {{ printf "%q" $text }}
}
```

The above payload is just an example. You can customize it as per your requirement. Here is Slack's official documentation for [sending messages using incoming webhooks](https://docs.slack.dev/messaging/sending-messages-using-incoming-webhooks/). Also see [Webhook for alerting](./99_alerting_webhook.md) for more examples of template variables.

:::info
- Each webhook URL sends to a single channel. To send alerts to more channels, add a webhook for each of them.
- The channel, name and icon come from the Slack app, and can't be changed in the payload.
:::
