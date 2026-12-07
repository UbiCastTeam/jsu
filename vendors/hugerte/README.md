# HugeRTE

MIT-licensed fork of TinyMCE 6: https://hugerte.org/

Download URLs:
* Application: https://www.npmjs.com/package/hugerte (only the minified files are kept)
* Languages: TinyMCE 6 community language packs, from the `langs6` directory of https://www.npmjs.com/package/tinymce-i18n
  (the global must be renamed from `tinymce` to `hugerte` and the language code must match the Django language code,
  for example `hugerte.addI18n("fr", ...)` instead of `tinymce.addI18n("fr_FR", ...)`).

The help plugin has no `fr` file for the keyboard navigation: `plugins/help/js/i18n/keynav/fr.js` is a copy of
`fr_FR.js` with the resource id changed to `hugerte.html-i18n.help-keynav.fr`.
