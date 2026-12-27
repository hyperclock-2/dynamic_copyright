# Dynamic Copyright

[ZentriGate Toolbox](https://zentrigate.com/) · [Source and issues](https://github.com/hyperclock-2/dynamic_copyright)

Keep a Backdrop CMS copyright notice current. Display the current year alone or use a start year to show a range.

## Setup

1. Open **Configuration → System → Dynamic Copyright Settings** at `admin/config/system/dynamic-copyright`.
2. Select **Show year range** and enter the first year, or turn the range off to show only this year. A blank start year also displays just this year.
3. Choose **Theme default**, **Left**, **Center** or **Right**, then save.
4. In **Structure → Layouts**, place the Dynamic Copyright block in a footer region.

Alignment applies to the text inside the block on every layout using it. To position the entire block, use the layout editor. For visible alignment leave enough width in the footer. The default adds no alignment rule. The words “All rights reserved.” can be localized through Backdrop interface translation. If a full-page cache retains last year's notice, clear that cache.

## Installation and upgrades

Copy the complete `dynamic_copyright` directory into your Backdrop modules directory. Enable the module under Functionality. For an existing installation, back up your files and database, update in place and clear caches. No uninstall or schema change is needed. Existing settings remain active. No extra JavaScript is required.

## Credits and license

Originally developed by Max Elements as part of the Max Elements Toolbox. Now maintained by [ZentriGate](https://zentrigate.com/) under the same [hyperclock-2](https://github.com/hyperclock-2) account.

[GPL-2.0-or-later](LICENSE.txt). See [change history](CHANGELOG.md).
