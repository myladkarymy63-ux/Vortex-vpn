# VORTEX VPN

A lightweight Persian RTL PWA for collecting V2Ray configuration links and handing them off to v2rayNG.

## Features
- Fetches public subscription text sources.
- Filters Reality, VLESS, or all supported links.
- Copies a configuration or hands it off to v2rayNG.
- Installable PWA shell and GitHub Pages deployment workflow.

## Important
This is a configuration manager, not a VPN tunnel. It does not ping servers or verify that Reality credentials are working. Test connections in v2rayNG. Public configuration links may be unstable or untrusted; do not use them for sensitive traffic.

## Deploy
In GitHub, open **Settings → Pages** and select **GitHub Actions** as the build and deployment source. The workflow deploys the site after each push to `main`.

## Sources
- https://raw.githubusercontent.com/barry-far/V2ray-config/main/Splitted-By-Protocol/vless.txt
- https://raw.githubusercontent.com/barry-far/V2ray-config/main/All_Configs_Sub.txt
- https://raw.githubusercontent.com/barry-far/V2ray-config/main/Sub1.txt
