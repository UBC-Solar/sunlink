# How to Set Up Tailscale on iOS / iPadOS (iPhone, iPad)

*Created: 2026-12-09*

Telemetry services such as Grafana and InfluxDB can only be reached from inside the team's Tailscale network. See [TAILSCALE_SETUP.md](TAILSCALE_SETUP.md) for why we use it and how to set up Windows or Linux. This page is for **iOS / iPadOS only** (iPhone and iPad). It is not for Mac. You log in with an **auth key**, so you don't need a Tailscale account of your own.

## Before you start

- An iPhone or iPad on **iOS / iPadOS 16 or later** (Settings → General → About → iOS Version).
- An **auth key** from your team lead. It looks like `tskey-auth-…`.
  - Treat it like a password. Don't post it in a channel or share it with anyone else.
  - It is case-sensitive. Copy and paste it instead of typing it.
  - Keys expire. If yours doesn't work, ask your lead for a new one.

## Steps

Screenshots are from an iPad. On an iPhone the screens look the same but narrower.

### 1. Install Tailscale

Open the **App Store**, search for **Tailscale** (published by Tailscale Inc.), and tap **GET**. If iOS asks to **add a VPN configuration** while you set up the app, tap **Allow** and confirm with Face ID, Touch ID or your passcode.

### 2. Tap the profile icon

Open Tailscale. The app shows **Needs Authentication** at the top. Tap the **profile icon** in the top-right corner.

<img src="images/tailscale-ios/1-open-profile.png" alt="Tailscale home screen showing Needs Authentication, with the profile icon in the top-right highlighted" width="360">

### 3. Tap "Log In…"

<img src="images/tailscale-ios/2-log-in.png" alt="Settings sheet with the Log In row highlighted" width="360">

### 4. Tap the three dots

On the **Accounts** screen, **do not tap Add Account…**. Tap the **three dots** in the top-right corner.

<img src="images/tailscale-ios/3-three-dots.png" alt="Accounts sheet with the three-dots button in the top-right highlighted" width="360">

### 5. Tap "Use an auth key"

<img src="images/tailscale-ios/4-use-auth-key.png" alt="Advanced Login Options menu with Use an auth key highlighted" width="360">

### 6. Paste the auth key and tap "Log in"

Paste the key from your team lead into the field (the grey `tskey-auth-…` text is only an example), then tap **Log in** in the top-right corner. Leave **Use a custom coordination server** off.

<img src="images/tailscale-ios/5-paste-key.png" alt="Use an auth key sheet with the key field and the Log in button highlighted" width="360">

### 7. Check that you're connected

You should see something like this. The switch in the top-left is on and says **Connected**, a **VPN** icon appears in the status bar, and the **UBC Solar Admin** device list appears below. Leave Tailscale connected whenever you need telemetry.

<img src="images/tailscale-ios/6-connected.png" alt="Tailscale connected to the UBC Solar Admin tailnet; device names and addresses are blurred" width="360">

### 8. Open Grafana

With Tailscale connected, open the Grafana link in **Safari**. The address changes from time to time, so get the current link and the login from your lead. Tip: tap **Share → Add to Home Screen** to open the pit dashboard with one tap.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| I can't find "Use an auth key" | It's under the **three dots** on the Accounts screen (step 4), not under **Add Account…**. Update the app from the App Store if it's missing. |
| The key is rejected | It may have expired, been used already (one-off keys work once), or been mistyped. Paste it again or ask your lead for a new key. |
| Connected, but Grafana won't load | Check that the switch is on and the VPN icon is showing. Turn Tailscale off and on again. Turn off any other VPN or iCloud Private Relay. |
| It keeps disconnecting | Profile icon → **VPN On Demand**, and turn it on so the connection comes back by itself. |
| My phone is lost, or I've left the team | Tell your lead so they can remove the device from the tailnet. |
