# My Antigravity Themes

A collection of custom **Google Antigravity** UI theme plugins with custom palettes, syntax highlighting, pixel-art wallpapers, and transparent plugin logos—tuned for comfortable reading on **W-LED LCD** screens.

## Included Themes

| Icon | Theme | Mode | Description |
| :---: | :--- | :---: | :--- |
| <img src="plugins/demon-slayer-infinity-castle/assets/logo.png" width="40" /> | **Demon Slayer: Infinity Castle** | Dark | Deep lacquer-wood charcoal, lantern-gold primary, and wisteria accents with moonlit valley & Infinity Castle wallpapers. |
| <img src="plugins/it-derry-night/assets/logo.png" width="40" /> | **IT: Derry Night** | Dark | Pure horror Derry slate theme with solid crimson-balloon primary (`#D92B2B`) and Deadlight orange-amber highlights. |
| <img src="plugins/jumanji/assets/logo.png" width="40" /> | **Jumanji** | Dark | Mossy emerald-charcoal surfaces, aged parchment ink, and vintage brass accents with jungle board & ruins wallpapers. |
| <img src="plugins/morning-matcha/assets/logo.png" width="40" /> | **Morning Matcha** | Light | Glare-free mist-green surfaces, deep forest ink, and sage accents with sunrise tea terrace & misty pine wallpapers. |
| <img src="plugins/pixel-city-night/assets/logo.png" width="40" /> | **Pixel City Night** | Dark | Matte indigo-charcoal night sky with warm amber window accents and Home, Chat & SVG Chat Column wallpapers. |
| <img src="plugins/salesforce-cloud-dusk/assets/logo.png" width="40" /> | **Salesforce Cloud Dusk** | Dark | Dusk twilight slate-navy with warm cloud-cream text and soft Salesforce sky-blue accents. |

## Install
### Ask Antigravity to Install (Easiest)

Paste this prompt into Antigravity:

```txt
Install the themes from https://github.com/srinu2003/my-antigravity-themes and let me choose which themes to install.
```

### Windows (PowerShell)
Copy any (or all) folders from `plugins/` into your global Antigravity plugins directory:
```powershell
git clone https://github.com/srinu2003/my-antigravity-themes.git
Copy-Item -Path .\my-antigravity-themes\plugins\* -Destination "$env:USERPROFILE\.gemini\config\plugins\" -Recurse -Force
```

### macOS / Linux
```bash
git clone https://github.com/srinu2003/my-antigravity-themes.git
cp -r my-antigravity-themes/plugins/* ~/.gemini/config/plugins/
```

Then apply any theme under **Settings → Appearance → Preset** (or open its card in **Customizations / Plugins**).
