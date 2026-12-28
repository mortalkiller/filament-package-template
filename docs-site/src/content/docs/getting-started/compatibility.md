---
title: Compatibility
description: Runtime and development compatibility for template v2.
---

Template v2 declares PHP `^8.3`, Laravel 12 or 13, and Filament `^5.8.1`. CI covers the minimum runtime boundary, current Laravel 12 and 13 combinations, PHP through 8.5, and Windows.

`plugin` and `theme` depend on `filament/filament`. `forms`, `tables`, and `library` use the narrowest corresponding Filament package. Partial profiles only add full `filament/filament` as a development dependency when Workbench is selected.

The maintainer dependency `mortalkiller/filament-package-standard:^2.0` supports PHP 8.2+, but the full Filament runtime requires a secure dependency set that can no longer be resolved on PHP 8.2 ([upstream OpenSpout advisory](https://github.com/openspout/openspout/security/advisories/GHSA-84qc-g7hh-cwgg)). The minimum-runtime CI tests the lowest installable dependencies on PHP 8.3 with Composer security checks enabled.

Generated packages must keep declared compatibility aligned with actual CI evidence.
