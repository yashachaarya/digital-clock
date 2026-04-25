# Digital Clock Screensaver

A minimal CRT-style digital clock built with pure HTML, CSS, and JavaScript. No dependencies.

🔗 **Live demo:** https://digitalclocksaver.vercel.app

![Digital Clock Preview](https://digitalclocksaver.vercel.app)

## Features

- Seven-segment LCD display with cyan glow
- AM/PM indicator
- Day of week + full date
- Live trending headlines ticker (sourced from X/Twitter)
- CRT scanline overlay + vignette effect
- Subtle screen flicker animation
- Ghost segments (inactive segments dimly visible like a real LCD)
- Italic skew for authentic digital clock feel

## Use as a Screensaver

### Mac
- Install [WebViewScreenSaver](https://github.com/liquidx/webviewscreensaver)
- Point it to `https://digitalclocksaver.vercel.app`

### Windows
- Use [Lively Wallpaper](https://github.com/rocksdanister/lively) (free)
- Set the URL as a web wallpaper/screensaver

### Raspberry Pi / TV
```bash
chromium-browser --kiosk --noerrdialogs --disable-infobars https://digitalclocksaver.vercel.app
```

## Run Locally

No build step needed — just open `index.html` in any browser.

```bash
git clone https://github.com/yashachaarya/digital-clock.git
cd digital-clock
open index.html
```

## License

MIT
