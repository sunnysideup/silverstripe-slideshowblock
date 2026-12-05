# Slide Show Block

[![Build Status](https://travis-ci.org/sunnysideup/silverstripe-slideshowblock.svg?branch=master)](https://travis-ci.org/sunnysideup/silverstripe-slideshowblock)
[![Scrutinizer Code Quality](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-slideshowblock/badges/quality-score.png?b=master)](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-slideshowblock/?branch=master)
[![codecov.io](https://codecov.io/github/sunnysideup/silverstripe-slideshowblock/coverage.svg?branch=master)](https://codecov.io/github/sunnysideup/silverstripe-slideshowblock?branch=master)

[![Latest Stable Version](https://poser.pugx.org/sunnysideup/slideshowblock/version)](https://packagist.org/packages/sunnysideup/slideshowblock)
[![License](https://poser.pugx.org/sunnysideup/slideshowblock/license)](https://packagist.org/packages/sunnysideup/slideshowblock)
[![Monthly Downloads](https://poser.pugx.org/sunnysideup/slideshowblock/d/monthly)](https://packagist.org/packages/sunnysideup/slideshowblock)

## TL;DR

An Elemental block that tells a story as a deck of slides. On phones the slides
stack; from 48rem up they become a swipeable deck with dots, arrows, keyboard
support and a progress bar.

### Install

As a Composer module (from your own repository or a path repository):

```bash
composer require sunnysideup/slideshowblock
vendor/bin/sake dev/build flush=1
```

It needs `dnadesign/silverstripe-elemental` ^6 and
`symbiote/silverstripe-gridfieldextensions` ^5.2.

If you copy the module into your project instead, update `resource_module` in
`_config/slideshowblock.yml` so the CSS and JS can be found.

### What's in it

| Class | Files | Purpose |
|---|---|---|
| `SlideShowBlock` | `.php` `.ss` `.scss` `.js` | The block: deck shell, controls, slide list |
| `SlideShowBlockSlide` | `.php` `.ss` | Base slide (Versioned). Shared fields and the inline item editor |
| `SlideShowBlockSlideTitle` | `.php` `.ss` `.scss` `.js` | Big title, subtitle, light subtitle, pills |
| `SlideShowBlockSlideCards` | `.php` `.ss` `.scss` `.js` | Card grid. Style: Default / Warning / Plain. 2, 3, 4 or auto columns |
| `SlideShowBlockSlideProof` | `.php` `.ss` `.scss` `.js` | Big number plus reasons. JS counts the number up |
| `SlideShowBlockSlideTimeline` | `.php` `.ss` `.scss` `.js` | Bars scaled to the longest one |
| `SlideShowBlockSlideFlow` | `.php` `.ss` `.scss` `.js` | Boxes joined by arrows plus a bullet list |
| `SlideShowBlockSlidePricing` | `.php` `.ss` `.scss` `.js` | Factor sliders plus price bands |
| `SlideShowBlockSlideSteps` | `.php` `.ss` `.scss` `.js` | Numbered steps plus a button |
| `SlideShowBlockSlideItem` | `.php` | One row of a slide's list (Versioned) |
| `SlideShowBlockIcons` | `.php` | Line icons for cards (add more in YAML) |
| `SlideShowBlockImportTask` | `.php` | Builds a whole block from YAML |

Slide types are layouts, not specific slides, so one type can be used many
times. The Ship Shape deck uses Cards four times: problems, promises, hosting
and audits.

#### Lists are inline-editable

Each slide's lists (pills, cards, reasons, bars, steps, price bands…) are
`SlideShowBlockSlideItem` records, edited directly in the slide's form:
add a row, type, drag to reorder. No pop-ups. Each slide type says which
columns it needs (`$items_fields`, `$extra_items_fields`). Items are versioned
and owned by their slide, which is owned by the block, so publishing the page
or block publishes everything.

#### Highlighting words in a heading

Wrap words in asterisks: `Ship Shape *Hosting*` renders as
`Ship Shape <mark>Hosting</mark>`.

### Import the Ship Shape deck

```bash
# create a new draft page with the block on it
vendor/bin/sake dev/tasks/slideshowblock-import

# add it to an existing page (ID or URL segment), replace an earlier import, publish
vendor/bin/sake dev/tasks/slideshowblock-import "page=hosting&replace=1&publish=1"

# use your own file
vendor/bin/sake dev/tasks/slideshowblock-import "file=app/_content/my-deck.yml&page=12"
```

The content lives in `_content/mycontent.yml`. Keys are field names,
`Type` picks the slide class, and `Items` / `ExtraItems` are the two lists.

### Styling

All colours, radii and the slide height are CSS custom properties with zero
specificity, so a theme can restyle the block without recompiling:

```css
.slideshow {
    --slideshow-accent: var(--theme-sun);
    --slideshow-surface-2: #fdf8ec;
    --slideshow-slide-height: 36rem;
}
```

Each slide type loads only its own CSS, and only when that type is on the page.

### Build

Use your own builder or install `sunnysideup/sswebpack_engine_only` and then run:

- `vendor/bin/sake-npm-install-slideshowblock.sh` (if available)
- `vendor/bin/sake-npm-watch-slideshowblock.sh`
- `vendor/bin/sake-npm-build-slideshowblock.sh`

### Adding a slide type

1. `src/Slides/SlideShowBlockSlideXxx.php` extending `SlideShowBlockSlide`; set
   `$table_name`, `$singular_name`, `$layout_key` and `$items_fields`.
2. `templates/Sunnysideup/SlideShowBlock/Slides/SlideShowBlockSlideXxx.ss`.
3. `client/src/scss/slides/SlideShowBlockSlideXxx.scss`, then `npm run build`.
4. Optional: `client/src/js/slides/SlideShowBlockSlideXxx.js` and `$has_js = true`.
   Listen for the `slideshow:activate` / `slideshow:deactivate` events.
5. `dev/build flush=1`.

## Requirements

See [composer.json](composer.json) for details.

### Suggested modules

See [composer.json](composer.json) for details.

## Installation

```shell
composer require sunnysideup/slideshowblock
```

### Configuration

In the `_config` folder you will find the `slideshowblock.yml.example`
file that shows options for the configuration of this module.

We recommend that you:

1. copy these `slideshowblock.yml.example` files into your
   `app/_config` folder (where available - otherwise search for `private static $` in the module to see what can be configured)
2. remove the .example extension,
3. delete the lines you do not care about, and
4. adjust the configurations that you would like to use.

## Contributing

We welcome any contributions.
See [CONTRIBUTING.md](CONTRIBUTING.md) for more details.

## Paid assistance

You can pay us to create an improved / adapted version of this module for your own projects.
Please contact us if you like to find out more: [www.sunnysideup.co.nz](https://www.sunnysideup.co.nz).
For example, we can write tests for this module.

## Author

Sunny Side Up Ltd.

## Looking for Silverstripe Modules?

To find other modules, please visit [ssmods.com](https://ssmods.com/).
