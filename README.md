# NetNewsWire themes

Four article themes for [NetNewsWire](https://netnewswire.com/):

| Theme | Look | Install |
| --- | --- | --- |
| **Swiss** | The system sans, a heavy ink rule above the headline, hairlines between header, body and footer. Light and dark. | <a href="https://www.justinpurnell.com/netnewswire-themes/install/swiss/"><picture><source media="(prefers-color-scheme: dark)" srcset="screenshots/add-button-dark.svg"><img alt="Add Swiss to NetNewsWire" src="screenshots/add-button-light.svg" width="196" height="40"></picture></a> |
| **Pink Sheet** | Salmon paper, a display serif for headlines, a clean sans for text, blue links. Light and dark. | <a href="https://www.justinpurnell.com/netnewswire-themes/install/pink-sheet/"><picture><source media="(prefers-color-scheme: dark)" srcset="screenshots/add-button-dark.svg"><img alt="Add Pink Sheet to NetNewsWire" src="screenshots/add-button-light.svg" width="196" height="40"></picture></a> |
| **Dismal Scientist** | A serif for headlines and text, a red rule above the title, a two-line drop cap, a condensed sans for bylines. Light and dark. | <a href="https://www.justinpurnell.com/netnewswire-themes/install/dismal-scientist/"><picture><source media="(prefers-color-scheme: dark)" srcset="screenshots/add-button-dark.svg"><img alt="Add Dismal Scientist to NetNewsWire" src="screenshots/add-button-light.svg" width="196" height="40"></picture></a> |
| **Legacy Accessible** | Plain, light only, built around a colour-blind-aware palette. | <a href="https://www.justinpurnell.com/netnewswire-themes/install/legacy-accessible/"><picture><source media="(prefers-color-scheme: dark)" srcset="screenshots/add-button-dark.svg"><img alt="Add Legacy Accessible to NetNewsWire" src="screenshots/add-button-light.svg" width="196" height="40"></picture></a> |

Every theme follows the reader's text size, and on iPhone and iPad it follows the system's text size as well.
- Videos and other embeds fill the column at 16:9.
- Code blocks scroll sideways and never overflow the page.
- Themes with a dark appearance follow the system's.

## Install

On iPhone, iPad or Mac, tap a theme's **Add to NetNewsWire** button above. The button opens a small page that hands the theme to NetNewsWire, which asks before it adds it. You can also browse [all the themes](https://www.justinpurnell.com/netnewswire-themes/).

On a Mac you can instead download a theme's `.nnwtheme.zip` from the [latest release](../../releases/latest), unzip it, and double-click the `.nnwtheme` folder. Then choose the theme in **Settings → General → Article Theme**.

The themes are also listed in the [NetNewsWire Theme Marketplace](https://dave-atx.github.io/nnw-theme-marketplace/).

## Fonts

No font files ship with these themes. Each theme names its faces first, then fallbacks you already have:
- Pink Sheet asks for Financier Display and Metric, then falls back to New York and the system sans.
- Dismal Scientist asks for Economist Serif, then Equity A and B, then New York. For bylines and captions it asks for Econ Sans Cnd, then the system sans.

A face you have installed is used. Otherwise the theme falls back.

## How they're made

The bundles are generated from a design-token theme model, so each theme's colours, type and rules are the same values its charts and apps use. They are checked in WebKit across Mac, iPhone and iPad, in light and dark mode and at large text sizes, with NetNewsWire's own rendering files. Don't edit these files by hand: they are regenerated for each release.

## License

MIT. See [LICENSE](LICENSE).
