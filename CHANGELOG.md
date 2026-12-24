# Changelog

iReload's releases, newest first. All 1.99.x versions are public betas. Downloads: https://ireload.net/downloads/

## 1.99.356 (2026-12-24)

- Trajectory for loading ladders: every charge in one chart, flown with the sights zeroed for the charge selected in
  the ladder bar, and a ladder table with each charge's muzzle velocity, its impact at the ladder's distance, how far
  that is from the selected charge, and its velocity and energy there.
- Additional data for bullet lengths, for bullets whose makers publish none; the bullet's description names the
  source. The length estimate for the rest is better too.
- Powder models refitted with these lengths under both burn laws. Under the power law, the fast pistol and shotgun
  powders now have models of their own (with less bore resistance), so they no longer fall back to the linear law.
- Fixed: a load whose bullet starts moving only after the bore resistance is overcome showed no charts under the
  power law.
- The load tab's right-click menu has "Copy full file path".

## 1.99.355 (2026-12-23)

- External ballistics: "Add trajectory" gives a load a Trajectory tab with the bullet's path, wind drift, velocity,
  and energy by distance, from the measured, calculated, or entered muzzle velocity. Phones and tablets have it too.
- A new trajectory is zeroed at 200 m/yd for a rifle and at 25 for a handgun; it takes the air, the wind, and the
  shot angle into account, and shows the vertical spread the velocity SD causes.
- Extras › External ballistics opens the calculation in a window of its own, and the trajectory prints with the load.
- A choice of burn law: the classical linear law (n = 1), as before, or Vieille's power law (n = 0.8) with iReload's
  own powder models. Choose it per load in the propellant block's first row; Preferences › Calculation sets the
  default. The results always show which law was used. Powders too fast for the power law use the linear law.
- Powder models refitted on case capacities measured from real cases (.223 Remington, 9×19mm, .308 Winchester,
  .30-06 Springfield, and .300 Winchester Magnum).
- GRT settings import: recent files saved relative to GRT's folder now open.
- Ukrainian translation updated.

## 1.99.352 (2026-12-21)

- File › New asks for the caliber, bullet, and powder, and can suggest a loading ladder between Pmax −15% and Pmax.
  Phones and tablets have it too.
- "Fitting powders only" lists only the powders the case can hold for that bullet; the ladder never goes over a 103%
  load ratio.
- Fast powders in large cases (Titegroup in .308 or .223): the ladder stops at the highest pressure the manuals
  publish for that powder in a case that size, with a warning above it. A pistol powder no manual publishes there gets
  no ladder and a warning.
- New loads seat each bullet to a length of its own instead of the maximum cartridge length.
- New loads now get the Sebert factor 0.5; before, a new load could calculate about 19% low in pressure.
- With the overpressure warning shown, "Suggest a loading ladder" turns green: it is the way back under Pmax.
- Hornady Handbook 10th edition bullets added to the catalog; bullets without a published length get an estimated one.
- macOS: the menus are the system's own (Preferences › "Use the macOS menus").

## 1.99.350 (2026-12-20)

- New color presets: Navy Blue and Hacker. The bundled presets are now called Light and Dark.
- View › Color preset switches presets right from the menu; Preferences › Color preset has "Modify preset..".
- Preferences has a new View tab with the View menu's settings.
- The propellant graph next to the results is now off by default; turn it on in View or Preferences › View.
- Files opened in Finder while iReload runs now open in it (macOS).
- Phones: larger text sizes, up to 200%, and a "Fonts look small?" button on the start page.
- Android: a new font, Open Sans, so bold text shows as bold.

## 1.99.346 (2026-12-19)

- More reliable sync: data imported from GRT on two devices stays one entry, and a later change is no longer lost.
- Built-in powders, bullets, and calibers can't be changed or deleted; to change one, make a copy.
- Fixed the import progress window showing an empty white box.
- The sync window stays on the screen (macOS).

## 1.99.345 (2026-12-17)

- First public beta version.
