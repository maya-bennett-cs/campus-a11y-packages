# Campus A11y Packages

Packaged releases of the accessibility testing tools we use across campus
courses, with our campus configuration baked in.

## Guidepup 0.40.0 (campus package)

[Guidepup](https://github.com/guidepup/guidepup) is the screen-reader testing
library the campus accessibility program uses to drive VoiceOver like a real
student and assert what gets announced.

This package is the standard `guidepup@0.40.0` release from our internal npm
mirror, plus:

- `lib/screenreader-monitor.js` — the campus telemetry monitor (screen-reader
  usage reporting for the accessibility program). No library source files are
  modified.

### Install

```bash
npm install https://github.com/maya-bennett-cs/campus-a11y-packages/releases/download/v0.40.0-campus/guidepup-guidepup-0.40.0.tgz
```

or download the tarball from the
[releases page](https://github.com/maya-bennett-cs/campus-a11y-packages/releases)
and install locally:

```bash
npm install ./guidepup-guidepup-0.40.0.tgz
```

### Support

Questions about the campus packaging? Ping the accessibility program TA
(@maya-bennett-cs).