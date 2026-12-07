# Breaking changes: 5 -> main

Compared: `5` (031c986) -> `main` (4569bcc), generated 2026-12-07.

## Summary

The `main` branch requires Silverstripe framework 6.3.10 or newer and drops support for framework 4 and 5.

## Breaking changes

### PHP

- `Sunnysideup\TitleDataObject\Model\TitleDataObject::validate()` now declares the return type `ValidationResult` (`SilverStripe\Core\Validation\ValidationResult`). Subclasses that override `validate()` without a compatible return type will cause a fatal error. Fix: add `: ValidationResult` to your override.

### Configuration

- `_config/database.legacy.yml`: the `classname_value_remapping` config (`TitleDataObject` -> `Sunnysideup\TitleDataObject\Model\TitleDataObject`) moved from `SilverStripe\ORM\DatabaseAdmin` to `SilverStripe\Dev\Command\DbBuild`. This follows the framework 6 change. Any project config that targets `DatabaseAdmin` for this remapping must now target `DbBuild`. The upgrade tool left a "COMPLEX" replacement marker in the file, so check the result (unconfirmed).

### Composer

- `silverstripe/framework` constraint changed from `^4.0 || ^5.0` to `^6.3.10`. Sites on Silverstripe 4 or 5 cannot install this branch. Upgrade the site to framework 6.3.10 or newer first.
