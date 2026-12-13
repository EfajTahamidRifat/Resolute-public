# Resolute E2E: 1/16 passed

| Test | Result | Detail | Screenshot |
|---|---|---|---|
| 01-install | ✅ | Success |  |
| 02-launch | ❌ | process id none; first window: Window{aae3b53 u0 com.google.android.apps.nexuslauncher/com.google.android.apps.nexuslauncher.NexusLauncherActivity}; rebuilt with: com.android.internal.display.cutout.emulation.corner; says Chrome: ['Chrome'] | 02-launch.png |
| 03-load-example | ❌ | page title: None | 03-example.png |
| 04-load-wikipedia | ❌ | page text not found | 04-wikipedia.png |
| 05-store-install-ublock-lite | ❌ | store page not found through DevTools | 05-ublock-store.png |
| 06-store-install-metamask | ❌ | store page not found through DevTools | 06-metamask-store.png |
| 07-extensions-listed | ❌ | uBlock Origin Lite page opens: False; MetaMask running: False |  |
| 08-wallet-opens | ❌ | test page did not load | 08-page.png |
| 09-wallet-setup | ❌ | ended on none; clicked: []; last screen buttons: no MetaMask page | 09-wallet.png |
| 10-wallet-approve | ❌ | test page did not load | 10-page.png |
| 11-wallet-after-cleanup | ❌ | test page did not load | 11-page.png |
| 12-open-extension-from-toolbar | ❌ | no Extensions button on the toolbar | 12-toolbar.png |
| 13-resolute-home | ❌ | no new tab page target found | 13-home.png |
| 15-tabs-and-workspaces | ❌ | no tab switcher button on the toolbar | 15-toolbar.png |
| 16-shield-blocks-scam-site | ❌ | no warning page; pages: [] | 16-shield.png |
| 14-home-survives-rebuild | ❌ | font bigger: Window{f53e429 u0 com.google.android.apps.nexuslauncher/com.google.android.apps.nexuslauncher.NexusLauncherActivity}; font normal: Window{54ec264 u0 com.google.android.apps.nexuslauncher/com.google.android.apps.nexuslauncher.NexusLauncherActivity}; restart: Window{54ec264 u0 com.google.android.apps.nexuslauncher/com.google.android.apps.nexuslauncher.NexusLauncherActivity}; still on start-up screen: False; no Resolute Home tab | 14-restart.png |
