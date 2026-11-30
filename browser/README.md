# Chaotyk Browser 3.2.0

Download Chaotyk-Browser-3.2.0.apk and install it over the existing browser. Do not uninstall first. Included Arcade script: 3.14.0, all 18 games with keyboard/touch support.

App updates continue using the existing app-update.txt feed. Arcade script updates use scripts/chaotyk-arcade.user.js independently of browser releases. Automatic script checks occur on resume when due and every 15 minutes while the browser is open. Changes apply after reloading a page. Global and per-script automatic-update preferences are respected.

Recognized bundled or official Arcade copies upgrade in place, preserving their storage ID, disabled flag, auto-update setting, and source restore point. Unknown edits are not overwritten silently.

Validation: Android compilation/signature verification; original Browser certificate retained; script migration/reimport/future-update tests; updater version/identity/scope rejection tests; native script import/export tests; runner URL/storage/navigation tests; 18-game launch and tablet touch checks; Chain Panic and Layup Launch gameplay regression tests; GigaGems both modes. Physical-device upgrade remains the final check.
