# Changelog

iReload's releases, newest first. All 1.99.x versions are public betas. Downloads: https://ireload.net/downloads/

## 1.99.358 (2026-12-31)

- Calibers: 92 more from Cartridges of the World (18th edition), with the book's misprints corrected, and the
.338 EnABELR and 6×47mm Lapua from Peterson's drawings. The caliber database shows the case type, can hide
obsolete cartridges, and has Expand all / Collapse all.
- Bullets: Remington, Prvi Partizan, Woodleigh, Norma, RWS, GECO, DoubleTap, Quality Cartridge, The Cast Bullet
Shop, Lightning Ammo, and Chey-Cast; Lyman's, Lee's, and RCBS's cast designs, linked to their molds, with Lyman's
measured G1s; more Speer bullets from the 14th edition. More bullets have caliper-measured lengths.
- File › Submit bullet measurements: send your own caliper-measured bullets for review, all in one upload.
Bullets already sent are left out until you change them.
- Powder models refit to the new bullet lengths under both burn laws.
- Databases: a simple propellant list (each maker's powders in one folder), the star header shows favorites only
or everything, sorting by any column gives one list (a third click brings the folders back), a Comment row in
the details, and bullet details in the loads' units. A double-click in a database opened for browsing applies
the entry to the current load after asking.
- Your own bullets and powders from your GRT files show as User, not GRT. The GRT import leaves out your bullets
that match a shipped bullet.
- Mobile: bullet and powder databases with search, details, and favorites, and "Show favorite items only".
- macOS: when sync fails with "No route to host", iReload points to the Local Network permission and opens its
settings.
- Every window stays on its screen. Scroll bars follow the system's setting.
- Windows 7: the 64-bit installer's default folder is Program Files\iReload.

## 1.99.357 (2026-12-29)

- Shotshells: iReload now has its own powder models for shotgun powders, fitted to the makers' published shotshell
loads. Preferences › "iReload's shotshell model" turns them off, and they're on by default.
- The 12 gauge models are fitted to 2¾" lead loads. Other gauges and hull lengths are modeled from those, and the
.410's powders (Alliant 410, H110, IMR 4227, and Lil'Gun) have models of their own.
- Vectan's shotgun powders are added from BPI's load guide, and ADI's from its 9th edition.
- Shotshell loads show only the inputs a shotshell uses, with shotshell labels and help texts, as GRT does. The export
leaves out the rows that don't apply, and a shotshell's .grtload is saved as GRT saves it.
- Loading ladders stop at the powder maker's maximum charge where the maker publishes one.
- More powder models:
- fitted for the first time: ADI AR 2206, AP50N, and AP100; Vihtavuori N105 and N540; Alliant BE-86; and Shooters
World Auto Pistol;
- refit to Vihtavuori's online load data and Shooters World's 2023 guide, with Shooters World's own powder data;
- estimated powders now work under the power law too.
- Lovex and Shooters World powders sold under several names are now linked as the same powder.
- Bullets: X-Treme's plated bullets are added, and more bullets have published or measured lengths.
- New calibers: 6.5 STW, 6.5×58mmR Krag, the Canadian Magnums, 8×50mmR Siamese (Type 45), and 8mm JDJ.
- GRT compatibility: copy and paste in measurement lists use GRT's format, so measurements copy between GRT and
iReload. Paste goes before the right-clicked row, and the input check gives GRT's error for a too-low shot-start
pressure.
- macOS: the installer can install for the current user only, into ~/Applications, with no administrator password.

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
