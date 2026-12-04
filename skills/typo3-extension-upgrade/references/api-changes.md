<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
<!-- SPDX-FileCopyrightText: Lufox Digital GmbH -->

# API Changes Reference

Search patterns, replacements, and key breaking changes organized by TYPO3 version upgrade path.

---

## v7 → v8 Upgrade

### Database Layer: TYPO3_DB → Doctrine DBAL

#### Search Pattern
```bash
grep -rn "\$GLOBALS\['TYPO3_DB'\]\|exec_SELECTquery\|exec_INSERTquery\|exec_UPDATEquery\|exec_DELETEquery" Classes/ Tests/
```

#### Replace

| Before (v7) | After (v8+) |
|-------------|-------------|
| `$GLOBALS['TYPO3_DB']->exec_SELECTquery()` | Use `QueryBuilder` |
| `$GLOBALS['TYPO3_DB']->exec_INSERTquery()` | `$queryBuilder->insert()` |
| `$GLOBALS['TYPO3_DB']->exec_UPDATEquery()` | `$queryBuilder->update()` |
| `$GLOBALS['TYPO3_DB']->exec_DELETEquery()` | `$queryBuilder->delete()` |
| `$GLOBALS['TYPO3_DB']->fullQuoteStr()` | `$queryBuilder->createNamedParameter()` |

#### Example Migration
```php
// Before (v7)
$rows = $GLOBALS['TYPO3_DB']->exec_SELECTgetRows('*', 'tt_content', 'pid=' . $pid);

// After (v8+)
$queryBuilder = GeneralUtility::makeInstance(ConnectionPool::class)->getQueryBuilderForTable('tt_content');
$rows = $queryBuilder
    ->select('*')
    ->from('tt_content')
    ->where($queryBuilder->expr()->eq('pid', $queryBuilder->createNamedParameter($pid, Connection::PARAM_INT)))
    ->executeQuery()
    ->fetchAllAssociative();
```

### ExtJS/Prototype Removal

#### Search Pattern
```bash
grep -rn "Ext\.onReady\|new Ext\.\|Prototype\.\|Element\.extend" Resources/
```

**Fix**: Replace with vanilla JavaScript or jQuery.

### Icon Factory

#### Search Pattern
```bash
grep -rn "IconUtility::\|t3skin\|t3lib_iconWorks" Classes/ Tests/
```

#### Replace

| Before | After |
|--------|-------|
| `IconUtility::getSpriteIcon()` | `IconFactory->getIcon()` |
| `IconUtility::getSpriteIconForRecord()` | `IconFactory->getIconForRecord()` |

---

## v8 → v9 Upgrade

### Site Configuration Introduction

#### Search Pattern
```bash
grep -rn "sys_domain\|config\.baseURL\|absRefPrefix\s*=\s*auto" Configuration/
```

**Fix**: Migrate to Site Configuration (`config/sites/*/config.yaml`).

### PSR-15 Middleware

#### Search Pattern
```bash
grep -rn "AbstractUserAuthentication\|tslib_fe\|tslib_cObj" Classes/ Tests/
```

#### Replace

| Before | After |
|--------|-------|
| `tslib_fe` | `TypoScriptFrontendController` |
| `tslib_cObj` | `ContentObjectRenderer` |
| Hook-based request handling | PSR-15 middleware |

### Routing API

#### Search Pattern
```bash
grep -rn "tx_realurl\|cooluri\|simulatestatic" Configuration/
```

**Fix**: Migrate to native TYPO3 Routing with Site Configuration.

### Signal/Slot Deprecation Start

#### Search Pattern
```bash
grep -rn "SignalSlotDispatcher\|->connect(" Classes/ Tests/
```

**Note**: Mark for migration to PSR-14 Events (complete in v10).

---

## v9 → v10 Upgrade

### Symfony 5 Upgrade

#### Search Pattern
```bash
grep -rn "Symfony\\\\Component\\\\Console\\\\Command\|setDescription\|setHelp" Classes/Command/
```

**Replace**: Update command registration to use `Services.yaml`.

### Dependency Injection

#### Search Pattern
```bash
grep -rn "GeneralUtility::makeInstance\|ObjectManager::get" Classes/ Tests/
```

**Replace**: Use constructor injection with `Services.yaml`.

```php
// Before
$service = GeneralUtility::makeInstance(MyService::class);

// After (Services.yaml)
services:
  Vendor\Extension\Service\MyService:
    public: true
```

### PSR-14 Events

#### Search Pattern
```bash
grep -rn "SignalSlotDispatcher\|->emit\|->connect(" Classes/ Tests/
```

#### Replace

| Before | After |
|--------|-------|
| Signal/Slot `connect()` | Event Listener via `Services.yaml` |
| Signal/Slot `dispatch()` | `EventDispatcher->dispatch(new Event())` |

### Fluid Namespace

#### Search Pattern
```bash
grep -rn "{namespace\|xmlns:f=" Resources/Private/
```

**Replace**: Use XML namespace declarations.
```html
<!-- Before -->
{namespace v=Vendor\Extension\ViewHelpers}

<!-- After -->
<html xmlns:f="http://typo3.org/ns/TYPO3/CMS/Fluid/ViewHelpers"
      xmlns:v="http://typo3.org/ns/Vendor/Extension/ViewHelpers"
      data-namespace-typo3-fluid="true">
```

---

## v10 → v11 Upgrade

### Fluid Standalone

#### Search Pattern
```bash
grep -rn "TYPO3Fluid\|StandaloneView\|setTemplatePathAndFilename" Classes/ Tests/
```

#### Replace
```php
// Before
$view->setTemplatePathAndFilename($templatePath);

// After
$view->setTemplate($templatePath);
$view->setTemplateRootPaths([$rootPath]);
```

### Backend Controller Changes

#### Search Pattern
```bash
grep -rn "extends ActionController\|AbstractModule" Classes/Controller/
```

**Note**: Backend modules must return `ResponseInterface`.

```php
// Before
public function indexAction() {
    $this->view->assign('data', $data);
}

// After
public function indexAction(): ResponseInterface {
    $this->view->assign('data', $data);
    return $this->htmlResponse();
}
```

### TCA Wizard Changes

#### Search Pattern
```bash
grep -rn "'wizards'\s*=>\|'wizard_'" Configuration/TCA/
```

**Replace**: Use `fieldControl`, `fieldInformation`, `fieldWizard`.

---

## v11 → v12 Upgrade

### Doctrine DBAL: PDO constants removed

TYPO3 v12 ships DBAL 3. The DBAL 4 changes that used to sit here moved to v12 → v13, where they belong.

#### Search Pattern
```bash
grep -rn "PDO::PARAM_" Classes/ Tests/
```

#### Replace

| Before | After |
|--------|-------|
| `PDO::PARAM_INT` | `Connection::PARAM_INT` |
| `PDO::PARAM_STR` | `Connection::PARAM_STR` |
| `PDO::PARAM_BOOL` | `Connection::PARAM_BOOL` |
| `PDO::PARAM_NULL` | `Connection::PARAM_NULL` |

#### Required Import
```php
use TYPO3\CMS\Core\Database\Connection;
```

### GeneralUtility Deprecated Methods

#### Search Pattern
```bash
grep -rn "GeneralUtility::_GET\|GeneralUtility::_POST\|GeneralUtility::_GP" Classes/ Tests/
```

#### Replace

| Before | After |
|--------|-------|
| `GeneralUtility::_GET('param')` | `$_GET['param'] ?? null` |
| `GeneralUtility::_POST('param')` | `$_POST['param'] ?? null` |
| `GeneralUtility::_GP('param')` | `$_GET['param'] ?? $_POST['param'] ?? null` |

#### For Controllers/Middleware (PSR-7)
```php
// GET parameters
$value = $request->getQueryParams()['param'] ?? null;

// POST parameters
$value = $request->getParsedBody()['param'] ?? null;
```

### TCA Required Field

#### Search Pattern
```bash
grep -rn "'eval'\s*=>\s*'[^']*required" Configuration/TCA/
```

#### Replace
```php
// Before
'config' => [
    'type' => 'input',
    'eval' => 'required,trim',
],

// After
'config' => [
    'type' => 'input',
    'required' => true,
    'eval' => 'trim',
],
```

### TCA inputLink → type=link

#### Search Pattern
```bash
grep -rn "'renderType' => 'inputLink'" Configuration/TCA/
```

#### Replace
```php
// Before (deprecated in v12)
'config' => [
    'type' => 'input',
    'renderType' => 'inputLink',
    'eval' => 'trim',
],

// After (v12+)
'config' => [
    'type' => 'link',
],
```

**Note**: The `type=link` field automatically handles link browsing, no `renderType` needed.

### Form Element Data Structure

#### Search Pattern
```bash
grep -rn "itemFormElID" Classes/ Tests/
```

#### Fix Pattern
```php
// Before (removed in v12)
$id = $this->data['parameterArray']['itemFormElID'];

// After
$baseId = str_replace(['[', ']'], '_', $this->data['parameterArray']['itemFormElName']);
$baseId = trim($baseId, '_');
```

### xml2array Null Handling

#### Search Pattern
```bash
grep -rn "xml2array" Classes/ Tests/
```

#### Fix Pattern
```php
// Before
if ($row['field'] !== '') {
    $config = GeneralUtility::xml2array($row['field']);
}

// After
if (!empty($row['field'])) {
    $config = (array) GeneralUtility::xml2array((string) $row['field']);
}
```

### FlexForm Structure (Fractor handles)

#### Search Pattern
```bash
grep -rn "<required>1</required>" Configuration/FlexForms/
```

**Fix**: Run Fractor - migrates to `<required>true</required>`.

### TypoScript Conditions

#### Search Pattern
```bash
grep -rn "\[end\]" Configuration/TypoScript/
```

**Replace**: `[end]` → `[global]` (Fractor handles).

### Click Menu Parameters

#### Search Pattern
```bash
grep -rn "BackendUtility::wrapClickMenuOnIcon\|getClickMenuOnIconTagParameters" Classes/ Tests/
```

**Fix**: Remove 4th parameter if `'true'` or `'1'`.

---

## v12 → v13 Upgrade

The `$TSFE` properties deprecated below are fully removed in v14.0 — see typo3-conformance's canonical [`v14-deprecations.md`](https://github.com/lufox-digital/typo3-conformance-skill/blob/main/skills/typo3-conformance/references/v14-deprecations.md) §1.3 (`TypoScriptFrontendController` removal, #107831) for the removal fact. This section keeps the v13 migration execution: search patterns and fix code.

### Doctrine DBAL 4: QueryBuilder execute() removed

Deprecated in v12, removed in v13 together with the DBAL 4 upgrade. It sat under v11 → v12 in earlier revisions of this file, which is one major too early.

#### Search Pattern
```bash
grep -rne "->execute()" Classes/ Tests/
```

#### Replace

| Before (DBAL 3.x) | After (DBAL 4.x) |
|-------------------|------------------|
| `$queryBuilder->execute()` (SELECT) | `$queryBuilder->executeQuery()` |
| `$queryBuilder->execute()` (INSERT/UPDATE/DELETE) | `$queryBuilder->executeStatement()` |

#### Example Migration
```php
// Before (DBAL 3.x)
$result = $queryBuilder
    ->select('*')
    ->from('pages')
    ->execute();

// After (DBAL 4.x)
$result = $queryBuilder
    ->select('*')
    ->from('pages')
    ->executeQuery();
```

#### ParameterType Enum (PHPStan Warning)

In Doctrine DBAL 4.x, type parameters changed from `int` to `ParameterType` enum:

```php
// This works but PHPStan may complain:
->createNamedParameter($value, Connection::PARAM_INT)

// PHPStan ignore pattern for dual v12/v13 compatibility:
# Build/phpstan.neon
parameters:
    ignoreErrors:
        - '~Parameter \\#2 \\$type of method .* expects .*, int given~'
```

**Note**: TYPO3 Core provides `Connection::PARAM_*` constants that work across versions, but PHPStan may still report type mismatches during the transition period

### Request Attributes (Critical)

#### Search Pattern
```bash
grep -rn "\$TSFE->fe_user\|\$GLOBALS\['TSFE'\]->fe_user" Classes/ Tests/
```

#### Replace

| Before (v12) | After (v13) |
|--------------|-------------|
| `$TSFE->fe_user` | `$request->getAttribute('frontend.user')` |
| `$TSFE->page` | `$request->getAttribute('frontend.page.information')->getPageRecord()` |
| `$TSFE->rootLine` | `$request->getAttribute('frontend.page.information')->getRootLine()` |
| `$TSFE->id` | `$request->getAttribute('frontend.page.information')->getId()` |

### Site Sets Introduction

#### Search Pattern
```bash
grep -rn "ext_typoscript_setup\.typoscript\|ext_typoscript_constants"
```

**Replace**: Migrate to Site Sets (`Configuration/Sets/`).

```yaml
# Configuration/Sets/MySet/config.yaml
name: vendor/my-set
label: My Extension Set
dependencies:
  - typo3/fluid-styled-content
```

### Backend Module Registration

#### Search Pattern
```bash
grep -rn "registerModule\|TYPO3_MOD_PATH" ext_tables.php
```

**Replace**: Use `Configuration/Backend/Modules.php`.

### TCA Type Changes

#### Search Pattern
```bash
grep -rn "'type'\s*=>\s*'text'" Configuration/TCA/
```

**Note**: Review `type => text` fields for migration to `type => json` where applicable.

---

## v13 → v14 Upgrade

For the full v14 removal and deprecation fact catalog, see typo3-conformance's canonical [`v14-deprecations.md`](https://github.com/lufox-digital/typo3-conformance-skill/blob/main/skills/typo3-conformance/references/v14-deprecations.md). This section keeps upgrade execution: search patterns and fix code.

### TypoScript/TSconfig Callables Require #[AsAllowedCallable] Attribute (Critical)

> **Breaking: #108054** - [Changelog](https://docs.typo3.org/c/typo3/cms-core/main/en-us/Changelog/14.0/Breaking-108054-EnforceExplicitOpt-inForTypoScriptTSconfigCallables.html) · canonical fact: v14-deprecations.md §1.9

TYPO3 v14 requires explicit opt-in for methods callable through TypoScript/TSconfig. Without the attribute, calls fail with `AllowedCallableException`.

#### Search Pattern
```bash
# Find TypoScript userFunc references
grep -rn "userFunc\|preUserFunc\|postUserFunc" Configuration/TypoScript/
# Find PHP classes referenced in TypoScript
grep -rne "->render\|->process" Configuration/TypoScript/ | grep -v "#"
```

#### Affected
- `userFunc` in USER/USER_INT content objects
- `preUserFunc`, `postUserFunc`, `preUserFuncInt`, `postUserFuncInt` in stdWrap
- TSconfig `renderFunc` in suggest wizard

**Fix**: Add `#[AsAllowedCallable]` attribute to all TypoScript-callable methods:

```php
use TYPO3\CMS\Core\Attribute\AsAllowedCallable;

class MyProcessor
{
    #[AsAllowedCallable]
    public function process(?string $content, array $conf, ServerRequestInterface $request): string
    {
        return $content ?? '';
    }
}
```

**Version Compatibility**: The attribute was backported to TYPO3 13.4.21. Extensions requiring `^13.4 || ^14.0` must update minimum to `^13.4.21 || ^14.0`.

**Note**: No Rector rule exists for this change. Manual review of TypoScript configurations required.

### ExtensionConfiguration::getAll() Removed (Critical)

#### Search Pattern
```bash
grep -rn "ExtensionConfiguration::getAll\|->getAll()" Classes/ Tests/
```

#### Replace
```php
// Before (removed in v14)
$allConfig = GeneralUtility::makeInstance(ExtensionConfiguration::class)->getAll();

// After - use $GLOBALS directly
$allConfig = $GLOBALS['TYPO3_CONF_VARS']['EXTENSIONS'] ?? [];

// Or for specific extension
$extConfig = $GLOBALS['TYPO3_CONF_VARS']['EXTENSIONS']['my_extension'] ?? [];
```

### Doctrine DBAL 4.x Type::getName() Removed

#### Search Pattern
```bash
grep -rne "->getName()\|Type::getName" Classes/ Tests/
```

#### Replace
```php
// Before (DBAL 3.x)
use Doctrine\DBAL\Types\Type;
$typeName = $column->getType()->getName();
if ($typeName === 'string' || $typeName === 'text') { }

// After (DBAL 4.x) - use instanceof checks
use Doctrine\DBAL\Types\StringType;
use Doctrine\DBAL\Types\TextType;
use Doctrine\DBAL\Types\BlobType;

$type = $column->getType();
if ($type instanceof StringType || $type instanceof TextType) { }
```

### Icon::SIZE_* Constants Replaced with IconSize Enum

**Removed in v14.0** (canonical fact: v14-deprecations.md §1.2).

#### Search Pattern
```bash
grep -rnE "Icon::SIZE_(SMALL|DEFAULT|MEDIUM|LARGE|MEGA|OVERLAY)" Classes/ Tests/
```

#### Replace
```php
// Before (deprecated)
use TYPO3\CMS\Core\Imaging\Icon;
$icon = $iconFactory->getIcon('actions-edit', Icon::SIZE_SMALL);

// After (v14+)
use TYPO3\CMS\Core\Imaging\IconSize;
$icon = $iconFactory->getIcon('actions-edit', IconSize::SMALL);
```

| Before | After |
|--------|-------|
| `Icon::SIZE_SMALL` | `IconSize::SMALL` |
| `Icon::SIZE_DEFAULT` | `IconSize::DEFAULT` |
| `Icon::SIZE_MEDIUM` | `IconSize::MEDIUM` |
| `Icon::SIZE_LARGE` | `IconSize::LARGE` |
| `Icon::SIZE_MEGA` | `IconSize::MEGA` |
| `Icon::SIZE_OVERLAY` | `IconSize::OVERLAY` |

### f:uri.resource Not Available in Non-Extbase Modules

#### Search Pattern
```bash
grep -rn "f:uri.resource\|<f:uri.resource" Resources/Private/
```

#### Replace
```html
<!-- Before (fails in non-Extbase backend modules) -->
<link rel="stylesheet" href="{f:uri.resource(path:'Css/backend.css')}" />

<!-- After - use EXT: syntax directly -->
<link rel="stylesheet" href="EXT:my_extension/Resources/Public/Css/backend.css" />
```

**Reason**: In TYPO3 v14, `f:uri.resource` requires an Extbase Request object which is not available in non-Extbase backend modules. Using `EXT:` syntax works in all contexts.

### Scheduler Interface Signature Changes

#### Search Pattern
```bash
grep -rn "AdditionalFieldProviderInterface\|getAdditionalFields" Classes/Task/
```

**Fix**: Match exact interface signature - remove type hints that don't match:
```php
// Before (may have extra type hints)
public function getAdditionalFields(
    array &$taskInfo,
    AbstractTask $task,  // ❌ Type hint not in interface
    SchedulerModuleController $parentObject
): array

// After - match interface exactly
public function getAdditionalFields(
    array &$taskInfo,
    $task,  // ✅ No type hint (matches interface)
    SchedulerModuleController $parentObject
): array
```

### Bootstrap 5 CSS Class Changes

TYPO3 v14 uses Bootstrap 5. Update CSS classes in templates.

#### Search Pattern
```bash
grep -rn "btn-default\|badge-primary\|badge-success\|badge-danger\|badge-warning\|badge-info" Resources/
```

#### Replace

| Before (Bootstrap 4) | After (Bootstrap 5) |
|---------------------|---------------------|
| `btn-default` | `btn-secondary` |
| `badge-primary` | `text-bg-primary` |
| `badge-success` | `text-bg-success` |
| `badge-danger` | `text-bg-danger` |
| `badge-warning` | `text-bg-warning` |
| `badge-info` | `text-bg-info` |

### TCA renderType vs type

When checking for custom TCA field types, use `renderType`, not `type`.

#### Search Pattern
```bash
grep -rn "\['config'\]\['type'\]" Classes/Hook/
```

#### Fix
```php
// ❌ Wrong - checks base type (input, text, etc.)
$renderType = $fieldConfig['config']['type'] ?? '';

// ✅ Correct - checks custom render type
$renderType = $fieldConfig['config']['renderType'] ?? '';
```

### ARIA Accessibility Requirements

TYPO3 v14 enforces stricter WCAG 2.1 AA compliance. Add ARIA attributes to templates.

#### Search Pattern
```bash
grep -rn "role=\"main\"\|aria-label\|aria-describedby" Resources/Private/
```

#### Required Additions
```html
<!-- Main content wrapper -->
<div class="module" role="main" aria-label="My Module">

<!-- Tables need captions -->
<table>
    <caption class="visually-hidden">List of items</caption>
    <thead>
        <tr>
            <th scope="col">Name</th>
        </tr>
    </thead>
</table>

<!-- Interactive elements need labels -->
<button aria-label="Delete item">
    <core:icon identifier="actions-delete" />
</button>
```

### Dual v13/v14 Compatibility Pattern

For extensions supporting both versions:

```php
// IconSize enum compatibility
use TYPO3\CMS\Core\Imaging\Icon;
use TYPO3\CMS\Core\Imaging\IconSize;

// Check if IconSize enum exists (v14+)
if (class_exists(IconSize::class)) {
    $size = IconSize::SMALL;
} else {
    $size = Icon::SIZE_SMALL;
}

// Or use string (works in both)
$icon = $iconFactory->getIcon('actions-edit', 'small');
```

### GeneralUtility::getIndpEnv() Deprecated -- Use NormalizedParams (v14.3)

> **Canonical fact entry**: v14-deprecations.md §2.4 `#109551`.
> **Deprecated: v14.3, scheduled for removal in v15.0**
> **Source**: `typo3/cms-core` v14.3.0 vendor source, `Classes/Utility/GeneralUtility.php` (the `@deprecated` tag is on the method itself).
> **Verify locally**: `grep -n -B5 "function getIndpEnv(" vendor/typo3/cms-core/Classes/Utility/GeneralUtility.php` -- shows the docblock with `@deprecated since TYPO3 v14.3, will be removed in TYPO3 v15.0` directly above the method signature (line ~2142 in v14.3.0).

`GeneralUtility::getIndpEnv($name)` is deprecated since **TYPO3 v14.3** and scheduled for removal in **v15.0**. Replacement is `NormalizedParams` from the PSR-7 request.

> ⚠️ Don't trust AI assistants on this deprecation timing. Gemini Code Assist has been observed claiming `getIndpEnv()` was deprecated in v13.0 / removed in v14.0, and that `NormalizedParams::createFromServerParams()` was removed in v14.0 in favour of a (non-existent) `NormalizedParamsFactory` class. All three claims are wrong -- verified false against `typo3/cms-core` v14.3.0 vendor source. Always verify deprecation timing by reading the `@deprecated` annotation in `vendor/typo3/cms-core/`.

#### Search Pattern
```bash
grep -rn "GeneralUtility::getIndpEnv\|::getIndpEnv(" Classes/ Tests/ Configuration/
```

**Method mapping** (`getIndpEnv($name)` → `NormalizedParams` method)

| `getIndpEnv()` argument | `NormalizedParams` method |
|---|---|
| `'REMOTE_ADDR'` | `getRemoteAddress()` |
| `'HTTP_HOST'` | `getHttpHost()` |
| `'TYPO3_SSL'` | `isHttps()` |
| `'HTTP_REFERER'` | `getHttpReferer()` |
| `'REQUEST_URI'` | `getRequestUri()` |
| `'SCRIPT_NAME'` | `getScriptName()` |
| `'TYPO3_REQUEST_HOST'` | `getRequestHost()` |
| `'TYPO3_REQUEST_URL'` | `getRequestUrl()` |
| `'TYPO3_SITE_URL'` | `getSiteUrl()` |
| `'TYPO3_SITE_PATH'` | `getSitePath()` |

#### Replace -- in controllers/middleware (request injected)
```php
// ❌ Before
$ip = GeneralUtility::getIndpEnv('REMOTE_ADDR');

// ✅ After (PSR-7 request available)
$ip = $request->getAttribute('normalizedParams')?->getRemoteAddress() ?? '';
```

#### Replace -- in services/auth services (no request injected)

For services where `ServerRequestInterface` cannot be injected (e.g. `AbstractAuthenticationService` subclasses, CLI commands), fall back through `$GLOBALS['TYPO3_REQUEST']` and finally re-create `NormalizedParams` from `$_SERVER`:

```php
use Psr\Http\Message\ServerRequestInterface;
use TYPO3\CMS\Core\Http\NormalizedParams;

private function getRemoteAddress(): string
{
    // 1. Prefer PSR-7 request (set in middleware-driven flows)
    $request = $GLOBALS['TYPO3_REQUEST'] ?? null;
    if ($request instanceof ServerRequestInterface) {
        $params = $request->getAttribute('normalizedParams');
        if ($params instanceof NormalizedParams) {
            return $params->getRemoteAddress();
        }
    }

    // 2. CLI / test fallback -- createFromServerParams() exists and is callable
    //    in v14.3 (verified at NormalizedParams.php:306, marked only @internal,
    //    NOT @deprecated).
    $confVars = $GLOBALS['TYPO3_CONF_VARS'] ?? null;
    $sysConf = is_array($confVars) && isset($confVars['SYS']) && is_array($confVars['SYS'])
        ? $confVars['SYS']
        : [];

    return NormalizedParams::createFromServerParams($_SERVER, $sysConf)->getRemoteAddress();
}
```

#### Dual-version compatibility (v12.4 + v13.4 + v14.3)

The migration is safe across the entire supported range with **no compatibility shims**: `NormalizedParams` has been part of TYPO3 since v9.4, and `normalizedParams` has been a request attribute since v10. Just migrate to `NormalizedParams` in one step -- it works on v12.4 / v13.4 / v14.3 unchanged, and silences the v14.3 deprecation.

**Reference migration**: [lufox-digital/t3x-nr-passkeys-be commit b2cfd8e](https://github.com/lufox-digital/t3x-nr-passkeys-be/commit/b2cfd8e) (v14.3 upgrade [#57](https://github.com/lufox-digital/t3x-nr-passkeys-be/pull/57)).

**No Rector rule yet** (as of v14.3 / typo3-rector 3.x). Manual `grep` + replace required.

### Additional v14 Changes

For the complete v14 removal and deprecation catalog beyond the migration recipes above, see typo3-conformance's canonical `v14-deprecations.md`. Monitor [Changelog-14](https://docs.typo3.org/c/typo3/cms-core/main/en-us/Changelog-14.html) for changes not yet catalogued.

---

## PHP 8.4 Compatibility

These changes are required for PHP 8.4 compatibility regardless of TYPO3 version.

### Implicit Nullable Parameters (Critical)

PHP 8.4 deprecates implicit nullable parameters. This affects all TYPO3 versions.

#### Search Pattern
```bash
# Find parameters with null default but no explicit nullable type.
# One line at a time, so a signature broken across lines slips through: this is
# a first pass, not the verdict. The authoritative check is a parser --
# `rector process --dry-run` with the PHP 8.4 set, or PHPStan at level 6+.
grep -rn '\(.*\$[a-zA-Z_]* = null\)' Classes/ Tests/ | grep -v '?[a-zA-Z_\\]*\s*\$'
```

#### Replace
```php
// ❌ Deprecated in PHP 8.4 (E_DEPRECATED), Error in PHP 9.0
public function foo(string $param = null): void
public function bar(array $config = null): void

// ✅ Required - Explicit nullable type
public function foo(?string $param = null): void
public function bar(?array $config = null): void
```

#### Common Occurrences
- FlexForm configuration parameters
- Optional service dependencies in constructors
- Default TCA configuration arrays
- Callback/hook method signatures

**Rector Rule**: Use `NullableTypeDeclarationRector` to auto-fix.

### TCA Items Array Format

#### Search Pattern
```bash
grep -rn "'items'\s*=>\s*\[" Configuration/TCA/ | grep -v "label"
```

#### Replace
```php
// ❌ Old format (deprecated)
'items' => [
    ['Label', 'value'],
    ['Other Label', 'other_value'],
],

// ✅ New format (TYPO3 v12+)
'items' => [
    ['label' => 'Label', 'value' => 'value'],
    ['label' => 'Other Label', 'value' => 'other_value'],
],
```

---

## PSR-7 Request Handling Patterns

### Query Parameter Access in Context Classes

When migrating context matching or middleware that needs request data:

#### Search Pattern
```bash
grep -rn "\$_GET\['\|\$_POST\['" Classes/ Tests/
```

#### Replace Pattern
```php
// ❌ Old pattern - doesn't work with PSR-7 request flow
$value = $_GET['param'] ?? null;

// ✅ TYPO3 v12+ - Use PSR-7 request from container/middleware
use Psr\Http\Message\ServerRequestInterface;

class MyContext
{
    private ?ServerRequestInterface $request = null;

    public function setRequest(ServerRequestInterface $request): self
    {
        $this->request = $request;
        return $this;
    }

    public function match(): bool
    {
        // Get from stored request first, fallback to GLOBALS
        $request = $this->request
            ?? $GLOBALS['TYPO3_REQUEST']
            ?? null;

        if ($request === null) {
            return false;
        }

        $value = $request->getQueryParams()['param'] ?? null;
        return $value === 'expected';
    }
}
```

### Middleware Request Passing

```php
// In middleware, pass request to context/service
public function process(
    ServerRequestInterface $request,
    RequestHandlerInterface $handler
): ResponseInterface {
    // Store request for context matching
    Container::get()->setRequest($request)->initMatching();

    return $handler->handle($request);
}
```

---

## SC_OPTIONS Hooks to PSR-14 Events

### Page Visibility Hooks (Critical for v12+)

SC_OPTIONS hooks for page visibility may not work correctly in TYPO3 v12+.

#### Search Pattern
```bash
grep -rn "SC_OPTIONS\['t3lib/class.t3lib_page.php'\]" ext_localconf.php
grep -rn "additionalQueryRestrictions" ext_localconf.php
```

**Issue**: Query restrictions registered in `additionalQueryRestrictions` may not be applied during page resolution in v12+.

**Solution**: Migrate to PSR-14 events:

```php
// Configuration/Services.yaml
services:
  Vendor\Extension\EventListener\PageAccessListener:
    tags:
      - name: event.listener
        identifier: 'vendor-extension/page-access'
        event: TYPO3\CMS\Core\Domain\Event\BeforePageIsRetrievedEvent
```

```php
// Classes/EventListener/PageAccessListener.php
use TYPO3\CMS\Core\Domain\Event\BeforePageIsRetrievedEvent;

final class PageAccessListener
{
    public function __invoke(BeforePageIsRetrievedEvent $event): void
    {
        // Check context and modify page access
        $pageId = $event->getPageId();
        // ... context matching logic
    }
}
```

**Note**: Test page visibility thoroughly after migration. Some hook-based restrictions require complete PSR-14 event migration to work correctly.

---

## Dual Version Compatibility Matrix

When supporting multiple versions (e.g., `^12.4 || ^13.4`):

| API | v11 | v12 | v13 | v14 |
|-----|-----|-----|-----|-----|
| `$GLOBALS['TYPO3_DB']` | ❌ | ❌ | ❌ | ❌ |
| `QueryBuilder` | ✅ | ✅ | ✅ | ✅ |
| `PDO::PARAM_*` | ✅ | ❌ | ❌ | ❌ |
| `Connection::PARAM_*` | ✅ | ✅ | ✅ | ✅ |
| `GeneralUtility::_GET()` | ✅ | ⚠️ | ❌ | ❌ |
| `$_GET['param'] ?? null` | ✅ | ✅ | ✅ | ✅ |
| `$TSFE->fe_user` | ✅ | ✅ | ⚠️ | ❌ |
| `$request->getAttribute('frontend.user')` | ❌ | ❌ | ✅ | ✅ |
| `GeneralUtility::getIndpEnv()` | ✅ | ✅ | ✅ | ⚠️ (v14.3) |
| `$request->getAttribute('normalizedParams')` | ✅ | ✅ | ✅ | ✅ |
| Signal/Slot | ⚠️ | ❌ | ❌ | ❌ |
| PSR-14 Events | ✅ | ✅ | ✅ | ✅ |

Legend: ✅ Supported | ⚠️ Deprecated | ❌ Removed

**Rule**: For dual compatibility, always use the older-version-compatible API.

---

## Quick Search Commands

```bash
# v7→v8: Old database API
grep -rn "TYPO3_DB\|exec_SELECTquery" Classes/ Tests/

# v8→v9: Old routing
grep -rn "tx_realurl\|cooluri\|sys_domain"

# v9→v10: Signal/Slot
grep -rn "SignalSlotDispatcher\|->connect(" Classes/ Tests/

# v10→v11: Old Fluid
grep -rn "setTemplatePathAndFilename" Classes/ Tests/

# v11→v12: PDO constants & deprecated methods
grep -rn "PDO::PARAM_\|GeneralUtility::_GET\|itemFormElID" Classes/ Tests/

# v12→v13: TSFE direct access
grep -rn "\$TSFE->fe_user\|\$TSFE->page\|\$TSFE->rootLine" Classes/ Tests/

# v13→v14.3: getIndpEnv() deprecation (use NormalizedParams)
grep -rn "GeneralUtility::getIndpEnv\|::getIndpEnv(" Classes/ Tests/ Configuration/

# PHP 8.4: Implicit nullable parameters (line-based; a signature broken across
# lines slips through -- confirm with `rector process --dry-run`)
grep -rn '\$[a-zA-Z_]* = null)' Classes/ Tests/ | grep -v '?'

# PHP 8.4: Old TCA items format
grep -rn "'items'\s*=>" Configuration/TCA/ | head -20

# PSR-7: Direct superglobal access
grep -rn "\$_GET\['\|\$_POST\['" Classes/ Tests/

# SC_OPTIONS hooks (may need PSR-14 migration)
grep -rn "SC_OPTIONS" ext_localconf.php

# All versions: Full deprecation scan
grep -rn "@deprecated\|trigger_error.*E_USER_DEPRECATED" Classes/ Tests/
```

---

## Verification Commands

After making changes:

```bash
# Static analysis
./vendor/bin/phpstan analyse

# Code style
./vendor/bin/php-cs-fixer fix --dry-run --diff

# Unit tests
./vendor/bin/phpunit --testsuite Unit

# Functional tests
./vendor/bin/phpunit --testsuite Functional
```

---

## Testing Infrastructure During Upgrades

When upgrading extensions, tests often need adjustments to work with new TYPO3 versions.

### Unit Test Container Isolation

In TYPO3 v12+, singleton services may persist state between tests. Reset the container before each test.

**`UnitTestCase` only.** `FunctionalTestCase` resets instance state through its own lifecycle — it calls `GeneralUtility::purgeInstances()` for you — and a hand-rolled reset in a functional test fights that rather than helping it. On `UnitTestCase`, prefer the property the testing framework provides, `protected bool $resetSingletonInstances = true;`, over calling the reset yourself.

#### Problem Pattern
```php
// Tests pass individually but fail when run together
// due to state pollution from singleton services
```

#### Fix Pattern
```php
use TYPO3\CMS\Core\Utility\GeneralUtility;

protected function setUp(): void
{
    parent::setUp();

    // Drop every singleton instance the previous test left behind.
    GeneralUtility::resetSingletonInstances([]);
}
```

Earlier revisions of this recipe followed the reset with
`Bootstrap::initializeBackendRouter()` and a comment claiming it flushed all
caches. It flushes nothing, and since v11.5 it does not exist: the method is
present in `TYPO3\CMS\Core\Core\Bootstrap` in v9.5 and v10.4 and gone from
v11.5, v12.4, v13.4 and v14.3 — checked against the core source for each. Copied
into a v12+ test it is a fatal undefined-method call in `setUp()`, which fails
every test in the class.

### Session State in Test Fixtures

When testing features that use session storage (e.g., context matching), disable sessions in fixtures:

#### CSV Fixture Pattern
```csv
# tx_myext_records.csv
# Set use_session=0 to prevent session state from persisting between tests
"tx_myext_records"
,"uid","pid","title","use_session","disabled"
,1,1,"Test Record",0,0
```

**Why**: Session-based features can cause flaky tests when session state persists between test runs.

### PHPUnit Configuration for Dual Version Support

When supporting `^12.4 || ^13.4`, PHPUnit configuration may need adjustments:

#### Coverage Driver Consideration
```xml
<!-- Build/phpunit/UnitTests.xml -->
<phpunit>
    <coverage>
        <!-- Requires xdebug or pcov extension -->
        <include>
            <directory suffix=".php">../../Classes</directory>
        </include>
    </coverage>
</phpunit>
```

#### CI without Coverage Driver
```bash
# If no coverage driver installed, use --no-coverage flag
./vendor/bin/phpunit --no-coverage
```

### Testing Framework Version Matrix

| TYPO3 Version | Testing Framework | PHPUnit |
|---------------|-------------------|---------|
| v11.5 | `^7.0` | `^9.0` |
| v12.4 | `^8.0` | `^10.0 \|\| ^11.0` |
| v13.4 | `^9.0` | `^11.0 \|\| ^12.0` |

### Database Credentials in DDEV

Functional tests in DDEV require database credentials:

```bash
# Auto-detect DDEV and set credentials
if command -v ddev &> /dev/null && ddev describe &> /dev/null; then
    export typo3DatabaseDriver=mysqli
    export typo3DatabaseHost=db
    export typo3DatabasePort=3306
    export typo3DatabaseName=db
    export typo3DatabaseUsername=db
    export typo3DatabasePassword=db
fi
```

### E2E Test Compatibility

Playwright E2E tests may need adjustments for TYPO3 version differences:

#### Locator Changes
```typescript
// TYPO3 v12 vs v13 may have different CSS selectors
// Use data-testid attributes for stability
await page.locator('[data-testid="login-submit"]').click();
```

#### Timeout Adjustments
```typescript
// TYPO3 v13 backend may take longer to initialize
test.setTimeout(60000); // 60 seconds for complex backend operations
```

---

## Tooling Configuration Changes

### PHPStan Deprecation Handling

Doctrine DBAL 4.x type changes may cause PHPStan warnings even with correct code:

```neon
# Build/phpstan.neon
parameters:
    ignoreErrors:
        # Doctrine DBAL 4.x ParameterType enum compatibility
        - '~Parameter \\#2 \\$type of method .* expects .*, int given~'
```

### GrumPHP with PHPStan

Prevent GrumPHP failures on non-PHP commits:

```yaml
# grumphp.yml
grumphp:
    tasks:
        phpstan:
            # Only trigger on PHP file changes
            triggered_by: ['php']
```

### Build Directory Organization

Modern TYPO3 extensions organize tooling in `Build/`:

```
Build/
├── phpstan.neon         # PHPStan configuration
├── phpunit/
│   ├── UnitTests.xml
│   └── FunctionalTests.xml
├── Scripts/
│   └── runTests.sh      # Test runner script
└── rector.php           # Rector configuration (optional)
```

### CI Workflow Path Updates

When moving configs to `Build/`, update CI workflows:

```yaml
# .github/workflows/ci.yml
- name: Run PHPStan
  run: vendor/bin/phpstan analyse -c Build/phpstan.neon

- name: Run Tests
  run: vendor/bin/phpunit -c Build/phpunit/UnitTests.xml
```

---

## Symfony Component Deprecations

TYPO3 extensions often use Symfony components directly. Be aware of these deprecations.

### PropertyInfo Type Class (Symfony 7.3+)

> **Source**: netresearch/sdk-api-universal-messenger CI fix (2024-12)

The `Symfony\Component\PropertyInfo\Type` class and its constants are deprecated since Symfony 7.3.

#### Search Pattern
```bash
grep -rn "PropertyInfo\\\\Type\|Type::BUILTIN_TYPE_" Classes/ Tests/
```

#### Replace

| Before (Deprecated) | After |
|---------------------|-------|
| `Type::BUILTIN_TYPE_BOOL` | `'bool'` |
| `Type::BUILTIN_TYPE_INT` | `'int'` |
| `Type::BUILTIN_TYPE_FLOAT` | `'float'` |
| `Type::BUILTIN_TYPE_STRING` | `'string'` |
| `Type::BUILTIN_TYPE_ARRAY` | `'array'` |
| `Type::BUILTIN_TYPE_OBJECT` | `'object'` |
| `Type::BUILTIN_TYPE_NULL` | `'null'` |
| `Type::BUILTIN_TYPE_CALLABLE` | `'callable'` |
| `Type::BUILTIN_TYPE_ITERABLE` | `'iterable'` |

#### Example Migration
```php
// Before (deprecated since Symfony 7.3)
use Symfony\Component\PropertyInfo\Type;

$encoder->addType(
    Type::BUILTIN_TYPE_BOOL,
    function ($name, $value) { /* ... */ }
);

// After - use string literal directly
$encoder->addType(
    'bool',
    function ($name, $value) { /* ... */ }
);
```

**PHPStan Detection**: Enable `phpstan/phpstan-deprecation-rules` to catch this automatically.

---

## Composer Dependency Version Constraints

### PHP Version Constraints

> **Source**: netresearch/sdk-api-universal-messenger CI fix (2024-12)

**Always specify minimum PHP version**, not just maximum:

```json
{
    "require": {
        "php": "^8.2"
    }
}
```

#### Common Mistakes
```json
// ❌ BAD: No minimum specified - breaks on older PHP
{
    "require": {
        "php": "<8.6.0"
    }
}

// ✅ GOOD: Clear version range
{
    "require": {
        "php": "^8.2"
    }
}
```

### Dependency PHP Version Conflicts

When supporting PHP 8.2, watch for dependencies that require newer PHP versions:

| Package | Version | Requires PHP |
|---------|---------|--------------|
| `symfony/http-client` | `^8.0` | PHP ≥8.4 |
| `symfony/http-client` | `^7.0` | PHP ≥8.2 |
| `magicsunday/jsonmapper` | `^3.0` | PHP ≥8.3 |
| `magicsunday/jsonmapper` | `^2.4` | PHP ≥8.1 |
| `phpunit/phpunit` | `^12.0` | PHP ≥8.3 |
| `phpunit/phpunit` | `^11.0` | PHP ≥8.2 |

#### Diagnosis Command
```bash
# Find what prevents a specific PHP version
composer why-not php:8.2
```

**Fix Pattern**: Downgrade dependencies to versions compatible with your minimum PHP:
```json
{
    "require": {
        "php": "^8.2"
    },
    "require-dev": {
        "symfony/http-client": "^7.0",
        "phpunit/phpunit": "^11.0"
    }
}
```

### CI Version Matrix Recommendations

Test against all supported PHP versions:

```yaml
# .github/workflows/ci.yml
strategy:
  matrix:
    php: ['8.2', '8.3', '8.4']
```

Ensure dependencies are compatible with your minimum PHP version in CI.
