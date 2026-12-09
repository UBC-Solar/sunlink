# How to Setup Tailscale to Access Production Data

*Last updated: 2026-12-09*

During driving sessions we collect millions of CAN messages on the Kvaser Memorator. To view this data we then take the SD card on the Memorator and use the `MemoratorUploader.py` script to upload the data to InfluxDB. However, this data can only be viewed on the computer which it is uploaded on. The problem here is that other teams like **Race Strategy** need to access this data somehow to analyze it and provide an optimal race strategy. To combat this problem we have set up a Tailscale network with Cloudflare tunnelling on the Bay computer which enables other members of the Tailscale network to access this data on `influxdb.telemetry.ubcsolar.com`. Below are the steps to get onto the Tailscale network.

For iPhone or iPad, see [TAILSCALE_SETUP_IOS.md](TAILSCALE_SETUP_IOS.md). Windows, macOS and Linux are below.

## Windows
1. Navigate to [Tailscale's website to download it for **Windows**](https://tailscale.com/download/windows)
2. Click **Download Tailscale for Windows**
3. Once downloaded run the .exe file
4. Agree to the terms and conditions and click **Install**
5. Once Tailscale is installed open **Powershell** as an administrator.
6. Run the command `tailscale up --auth-key <ASK_LEAD_FOR_AUTHKEY>`
7. Now you should be able to access services like `influxdb.telemetry.ubcsolar.com` and `grafana.telemetry.ubcsolar.com`. Make sure to sign in with `admin` and `new_password`.

## macOS
1. Navigate to [Tailscale's website to download it for **macOS**](https://tailscale.com/download/mac) and download the standalone app (the `.pkg`, not the App Store version)
2. Once downloaded run the .pkg file and click through the installer
3. Open **Tailscale** from Applications. If macOS asks to allow a VPN configuration or system extension, click **Allow** (you may need to approve it in **System Settings**)
4. Open **Terminal**. You don't need `sudo`.
5. Run the command `/Applications/Tailscale.app/Contents/MacOS/Tailscale up --auth-key <ASK_LEAD_FOR_AUTH_KEY>`
   - If you have set up the `tailscale` command-line shortcut, `tailscale up --auth-key <ASK_LEAD_FOR_AUTH_KEY>` does the same thing.
   - If it says `changing settings via 'tailscale up' requires mentioning all non-default flags`, run the command it prints, with your auth key in place of the hidden one.
6. Run `/Applications/Tailscale.app/Contents/MacOS/Tailscale status`. You should see a list of the team's devices.
7. Now you should be able to access the team's services. Ask your lead for the current links and logins, since the addresses change from time to time.

## Linux (Ubuntu)
1. Navigate to [Tailscale's website to download it for **Linux**](https://tailscale.com/download/linux) to see these same commands under the manual set up instructions.
2. Run `curl -fsSL https://pkgs.tailscale.com/stable/ubuntu/jammy.noarmor.gpg | sudo tee /usr/share/keyrings/tailscale-archive-keyring.gpg >/dev/null`
3. Then run `curl -fsSL https://pkgs.tailscale.com/stable/ubuntu/jammy.tailscale-keyring.list | sudo tee /etc/apt/sources.list.d/tailscale.list`
4. Then run `sudo apt-get update`
5. Then run `sudo apt-get install tailscale`
6. Then run `sudo tailscale up --auth-key <ASK_LEAD_FOR_AUTH_KEY>`
7. Now you should be able to access services like `influxdb.telemetry.ubcsolar.com` and `grafana.telemetry.ubcsolar.com`. Make sure to sign in with `admin` and `new_password`.
