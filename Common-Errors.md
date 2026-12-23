Here are some of the common problems you may experience with the plugin and how to resolve them.

## Login/Startup Errors

If the plugin cannot start or log in:

- Check the local service the tunnel points at is running
- For a quick tunnel (no domain), turn on **Auto Start Tunnel Install** so the plugin can download `cloudflared`
- For your own domain, set the **Domain** as well as the **Token**. A token on its own still starts a quick tunnel
- The log usually contains the exact reason. For more detail, set this plugin's **Plugin Logging Level** to **Debug**, or turn on **Homebridge Debug Mode** (Homebridge UI → Settings → Startup & Environment; a child bridge has its own Debug Mode in its child bridge settings), then restart

## Devices Not Appearing or Not Responding

- Restart Homebridge after any configuration change
- Check the local address the tunnel points at opens in a browser on the Homebridge machine

## Common Log Messages

- **"Missing required config: url or {protocol}://{hostname}:{port}"** - enter either a full URL, or a protocol, hostname and port
- **"Cannot have both url and hostname in config"** - use one or the other, not both
- **"Missing required config: token"** - a named tunnel needs its Cloudflare tunnel token
- **"Cloudflared error: ... is not found"** - `cloudflared` is not installed. A tunnel with your own domain needs you to install it yourself on the Homebridge machine, then restart

## Getting More Help

- Search the [existing issues](https://github.com/homebridge-plugins/homebridge-cloudflared-tunnel/issues?q=is%3Aissue) - someone may have had the same problem
- If not, please [open a support request](https://github.com/homebridge-plugins/homebridge-cloudflared-tunnel/issues/new/choose) and include your Homebridge log
