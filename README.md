# Dexter

A [T3 Code](https://github.com/pingdotgg/t3code) theme. Miami night, forensic lab, kill-room plastic: near-black with blood-red accents and spatter.

[View it on T3 Themes](https://t3themes.com/themes/dexter)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="screenshots/dark.png">
  <source media="(prefers-color-scheme: light)" srcset="screenshots/light.png">
  <img alt="Dexter theme in T3 Code" src="screenshots/dark.png">
</picture>

<details>
<summary>See both variants</summary>

### Dark

![Dexter, dark](screenshots/dark.png)

### Light

![Dexter, light](screenshots/light.png)

</details>

## Install

The theme uses a background image, so install it as files. Importing only the JSON gives you the colors and CSS without the spatter.

```sh
mkdir -p ~/.t3/userdata/themes
cd ~/.t3/userdata/themes
curl -fLO https://raw.githubusercontent.com/akshitkrnagpal/t3code-dexter-theme/main/dexter.json
curl -fLO https://raw.githubusercontent.com/akshitkrnagpal/t3code-dexter-theme/main/dexter.png
```

Run this on the machine that runs T3 Code, and keep both file names as they are. Then pick **Dexter** in **Settings → Appearance**.

If you already imported the JSON, delete that copy in **Settings → Themes** first. T3 Code prefers the saved copy, which has no image.

The theme includes custom CSS, so it needs a T3 Code version that supports theme CSS.

## Files

- `dexter.json`: colors, light variant and custom CSS
- `dexter.png`: the spatter background

## License

[MIT](LICENSE)
