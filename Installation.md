## 1. Install

### Homebridge UI

Simply go to the 'Plugins' page, search `Cloudflared` and install the `@homebridge-plugins/homebridge-cloudflared-tunnel` plugin.

### Manually

This will only work if you are using a platform which installs plugins globally.

```bash
sudo npm i -g @homebridge-plugins/homebridge-cloudflared-tunnel
```

## 2. Configure

If you use the Homebridge UI then a configuration screen will appear after installing the plugin where you can configure the tunnel and accept the Cloudflare notice.

1. Enter the local **URL** to share, and turn on **Auto Start Tunnel Install** in the plugin settings.
2. Restart Homebridge - the tunnel URL will be displayed in the logs.
3. For a permanent tunnel, install `cloudflared` on the Homebridge machine, then set your **Domain**, **Token** and **URL** in the plugin settings.

See the [[Configuration]] page for JSON configuration templates and other optional settings if editing the configuration manually.

## 3. Restart

And voila, your tunnel *should* start and expose your chosen local service.
