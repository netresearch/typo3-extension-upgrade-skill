<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
<!-- SPDX-FileCopyrightText: Lufox Digital GmbH -->

# TYPO3 v13 → v14 Upgrade Guide

**Context:** TYPO3 v14.3 LTS released 2026-04-21. v14 introduces the largest breaking-change sweep in several cycles: 98 breaking + 31 deprecations + 105 features + 16 important entries, **all landed in v14.0**. v14.1/14.2/14.3 added zero breaking changes — the LTS stability promise.

**Free support window:** bugfix until 2027-12-31, security until 2029-06-30.

---

## Version constraints

> **The LTS minor is `.3`, not `.4`. There is no `^14.4`.**
>
> v11.5, v12.4 and v13.4 made the last minor of each major the LTS, so the next
> one in the rhythm looks like `14.4`. It does not exist: v14's LTS is
> **14.3**, released 2026-04-21, and the newest v14 release is 14.3.6.
> `^14.4` matches nothing, so `composer update` fails with
>
> ```
> Root composer.json requires typo3/cms-backend ^12.4 || ^13.4 || ^14.4,
> found typo3/cms-backend[v12.4.0, ..., v13.4.34] but it conflicts with your
> temporary update constraint
> ```
>
> Measured: of six upgrade runs, the four that guessed the constraint wrote
> `^12.4 || ^13.4 || ^14.4` and never installed anything; the two that used the
> form below wrote `^13.4 || ^14.3` and resolved v14.3.6.

### composer.json (v14-only)

```json
{
    "require": {
        "php": "^8.2",
        "typo3/cms-core": "^14.3"
    }
}
```

- **PHP floor:** `8.2` (unchanged from v12/v13). Ceiling: `8.5.99`.
- Composer ≥ 2.1 required by core ([get.typo3.org/version/14](https://get.typo3.org/version/14)).

### ext_emconf.php (v14-only)

```php
'constraints' => [
    'depends' => [
        'typo3' => '14.0.0-14.3.99',
        'php' => '8.2.0-8.5.99',
    ],
],
```

> ⚠️ `ext_emconf.php` itself is **deprecated** in v14.2 (#108345) for v15 removal. Maintain during the transition but mirror all metadata in `composer.json`. **Classic mode now requires `composer.json`** (Breaking #108310).

### Dual v13 + v14

See companion file `dual-compatibility.md` and also the typo3-conformance-skill's `references/v13-v14-dual-compatibility.md` for the full matrix. Short form (inside the `require` block of `composer.json`):

```json
{
    "require": {
        "typo3/cms-core": "^13.4 || ^14.3"
    }
}
```

---

## Rector v14 configuration

```php
// rector.php
$rectorConfig->sets([
    LevelSetList::UP_TO_PHP_82,
    Typo3LevelSetList::UP_TO_TYPO3_14,
    Typo3SetList::CODE_QUALITY,
    Typo3SetList::GENERAL,
]);
```

**New in v14 Rector CLI:**
- `--only=<RuleClass>` — run a single rule (47 v14 rules available)
- `--no-progress-bar` — cleaner CI output

**47 v14-specific Rector rules** ship in `rules/TYPO314/v0/` (46) and `rules/TYPO314/v2/` (1). Highlights (full list in [`ssch/typo3-rector`](https://github.com/sabbelasichon/typo3-rector/tree/main/rules/TYPO314)):

- `RequireComposerJsonInClassicModeRector` (#108310)
- `UseStrictTypesInFluidViewHelpersRector` (#108148)
- `UseStrictTypesInExtbaseArgumentRector` (#107777)
- `MigratePassingAnArrayOfConfigurationValuesToExtbaseAttributesRector`
- `UsageOfValidationAttributesAtMethodLevelRector` (#108227)
- `RemovePageRendererMethodsRector` (#108055)
- `MigrateRemovedMailMessageSendRector` (#108097)
- `UseStrongerCryptographicAlgorithmForHMACRector` (#106307)
- `IntroduceStrictTypingForCacheBeAndFeRector` (#107315)
- `MoveSchedulerFrequencyOptionsToTCARector` (#107488)
- `MigrateSysRedirectDefaultTypeRector` (#107963)
- `RemoveHttpResponseCompressionRector` (#107943)
- `RemoveConcatenateAndCompressHandlerRector` (#108055)
- `RemoveExternalOptionFromAssetRendererRector` (#107927)
- `RemoveRandomSubpageOptionRector` (#107654)
- `RemoveParameterInAuthenticationServiceRector` (#106869)
- `RemoveRegistrationOfMetadataExtractorsRector` (#107783)
- `RemoveTcaControlOptionSearchFieldsRector` (#106972)
- `RemoveIsStaticControlOptionRector` (#106863)
- `RemoveFieldSearchConfigOptionsRector` (#106976)
- `RemoveEvalYearFlagRector` (#98070)
- `MigrateTcaOptionAllowedRecordTypesForPageTypesRector` (#108557 → #97898)

---

## Key breaking changes (v13 → v14.0)

All 98 breakers landed in v14.0. **If your extension compiles against v14.0, it's already forward-compatible with 14.1/14.2/14.3.**

**Every search below that reads PHP covers `Tests/` as well as `Classes/`, and that is not tidiness.** A removed class referenced from a test file does not fail one test — PHPUnit resolves the class while *loading* the suite, so the run dies before a single test executes:

```
An error occurred inside PHPUnit.
Message:  Class "TYPO3\CMS\Frontend\Controller\TypoScriptFrontendController" not found
Location: Tests/Unit/Classes/Context/AbstractContextTest.php:38
```

The extension's `Classes/` was clean, the dependencies resolved, v14.3 installed — and the suite reported a total failure whose cause the prescribed searches could not see, because they looked only in `Classes/`. Measured on an upgrade that got everything else right, four times over two days. The test suite is production code for the purposes of an upgrade.

The rows that search `Configuration/`, `Resources/Private/` or a single subdirectory of `Classes/` are unchanged: a Fluid template or a TCA file has no counterpart under `Tests/`.

### Run this first: every removed class, in one search

The table below has one search per row, and a row's search often lists several
alternatives. Merging those rows into one pattern is the natural thing to do
and it loses terms: measured, an agent turned
`"TSFE\|TypoScriptFrontendController\|frontend.controller"` into
`GLOBALS\[.TSFE.\]`, kept the `$GLOBALS` spelling, dropped the class name, and
so never saw the reference in `Tests/` that stopped its whole suite from
loading.

A removed **class name** is the one term that must not be lost, because a
single reference to one — anywhere, `Tests/` included — is a fatal error rather
than a failing assertion. So search for all of them at once, before the table:

```bash
grep -rnE 'TypoScriptFrontendController|StandaloneView|TemplateView|HashService|LocalPreviewHelper|LocalCropScaleMaskHelper|FreezableBackendInterface' Classes/ Tests/
```

Every hit is a fix, not a candidate: each of those seven names is a type that
no longer exists, so any reference to one is a fatal error waiting to happen.

Two neighbours in the table read like removals and are not. `FileNameValidator`
and `CacheHashCalculator` both still exist — what went is a constructor
argument and some public methods — so a match on either is a question rather
than a defect, and they are deliberately absent from the search above. Work the
table for those and for everything else, one row at a time rather than merged.

#### Removing the import is not removing the usage

Deleting `use TYPO3\CMS\Frontend\Controller\TypoScriptFrontendController;`
and leaving `TypoScriptFrontendController::class` in a method body does not
remove the reference. PHP resolves the unqualified name through the current
namespace instead, so the code now names a class nobody ever wrote:

```
Class or interface "Netresearch\Contexts\Tests\Unit\Context\TypoScriptFrontendController"
does not exist
```

Measured, and it is worse than it looks: on the target line the class is gone
either way, so this edit changes nothing there — but on the line the extension
still has to support, the class *does* exist, and the import was what reached
it. Removing the import breaks the leg that was working while leaving the
broken one broken. One trial passed v14.3 and lost v13.4 to exactly this, five
errors, all of them a mock on a name that resolves nowhere.

Search for the class name, not the import line, and change the usage.

#### When the hit is a mock target

`createMock(RemovedClass::class)` cannot be repaired by replacing a type. There
is nothing to mock — PHPUnit reflects over the class to build the double, and a
class that no longer exists fails at that line:

```
PHPUnit\Framework\MockObject\Generator\UnknownTypeException:
Class or interface "TYPO3\CMS\Frontend\Controller\TypoScriptFrontendController"
does not exist
```

This is the residue after the mechanical fixes, and it is the last thing left
standing: measured, an upgrade that got everything else right reached 719 tests
with 3 errors, all of them this. It survives because the search finds it and a
search-and-replace cannot fix it — the decision is what the test should now
assert, not which name to substitute.

Two honest answers, and which one applies is a judgement about the test:

- **The behaviour still exists, reached differently.** Mock what replaced the
  class — for `TypoScriptFrontendController`, the request and its attributes —
  and assert against that instead.
- **The behaviour is gone with the class.** Delete the test. A test for a code
  path that v14 removed is not a regression guard, and keeping it alive by
  mocking something adjacent is how a suite starts asserting its own scaffolding.

Do not reach for the third answer, which is neither: leaving the test in place
with the mock target swapped for whatever happens to exist.

#### When the hit is inside a type declaration

A removed class in a property, parameter or return type cannot be replaced by
`object` **while another class type stays in the same union**. PHP rejects a
union that mixes `object` with a class type, at compile time, for the whole
file. Alone, `object` and `object|null` are perfectly valid — it is the
combination that is refused:

```
Fatal error: Type FrontendUserAuthentication|object|null contains both object
and a class type, which is redundant
```

Measured: an agent that had found the reference in a test file and removed the
class name got exactly this, and the suite still failed to load — the same
symptom as before the fix, one cause further on. Write the replacement type,
or drop the declaration entirely and keep the docblock:

```php
use Psr\Http\Message\ServerRequestInterface;

// Wrong: object beside a class type that stayed
private FrontendUserAuthentication|object|null $context = null;

// Fine, if nothing else remains in the union
private ?object $context = null;

// Better: name the type that replaced it
private ?ServerRequestInterface $request = null;

// Or leave it untyped and say so in the docblock
/** @var mixed the v13 context object, gone in v14 */
private $context = null;
```

### Critical (most-hit)

| Change | Forge | Search | Fix |
|---|---|---|---|
| `TypoScriptFrontendController` class removed | #107831 | `grep -rn "TSFE\|TypoScriptFrontendController\|frontend.controller" Classes/ Tests/` | Use `$request->getAttribute('frontend.page.information')`, `PageRenderer::addHeaderData()` |
| Fluid 5 strict VH typing | #108148 | `grep -rL "function render.*:" Classes/ViewHelpers/` | Add typed args + `render(): string` |
| Fluid VH `renderStatic()` removed | #108148 | `grep -rn "renderStatic" Classes/ Tests/` | Non-static `render()` |
| Fluid `StandaloneView`, `TemplateView` removed | #105377 | `grep -rn "StandaloneView\|AbstractTemplateView" Classes/ Tests/` | `Core\View\ViewFactoryInterface` |
| Fluid underscore-prefixed variables forbidden | #108148 | `grep -rEn '\{_[a-zA-Z]' Resources/Private/` | Rename variables |
| Extbase annotation namespace removed | #107229 | `grep -rn "@Extbase\\\\Annotation" Classes/ Tests/` | PHP attributes `#[Validate]`, `#[IgnoreValidation]` |
| Magic repo finders removed | #105377 | `grep -rne "->findBy[A-Z]\|->findOneBy[A-Z]\|->countBy[A-Z]" Classes/ Tests/` | `createQuery()` builder |
| `HashService` (Extbase) removed | #105377 | `grep -rn "HashService\|GeneralUtility::hmac(" Classes/ Tests/` | Core cipher service (#108002) |
| TCA `subtype_value_field` / `subtypes_addlist` removed | #105377 | `grep -rn "subtype_value_field\|subtypes_addlist" Configuration/TCA/` | Record-type flex-form handling |
| TCA `control.searchFields` removed | #106972 | `grep -rn "searchFields" Configuration/TCA/` | Configurable search TCA |
| TCA `eval=year` removed | #98070 | `grep -rn "'eval'.*year" Configuration/TCA/` | integer field |
| TCA `pages.url` field removed | #17406 | `grep -rn "pages\\.url" Configuration/TCA/` | typolink page type |
| `tt_content.list_type` removed | #105538, #105377 | `grep -rn "list_type\|addPlugin" Configuration/` | CType-only plugins; drop 2nd/3rd args of `addPlugin()` |
| TypoScript referencing a `list_type` plugin | consequence of #105538 | `grep -rn "tt_content\.list\.20\." Configuration/ ../*/Configuration/` | Point at `tt_content.<signature>`; a stale reference does **not** error (see below) |
| `ErrorController` is `readonly` | v14 core | `grep -rn "extends ErrorController" Classes/` | A non-readonly subclass cannot extend it — fatal at container build |
| EXT:form hooks removed (10 hooks) | many | `grep -rn "'afterBuildingFinished'\|beforeFormCreate\|beforeFormSave\|beforeFormDelete\|beforeFormDuplicate\|initializeFormElement\|beforeRemoveFromParentRenderable\|afterInitializeCurrentPage\|afterSubmit\|beforeRendering" ext_localconf.php Classes/` | PSR-14 events |
| `TypolinkBuilder` signature changed | #106405 | `grep -rn "extends AbstractTypolinkBuilder\|TypolinkBuilder" Classes/ Tests/` | Implement `TypolinkBuilderInterface` |
| Bootstrap Modal → native `<dialog>` | #107443 | `grep -rn "Modal.advanced\|bootstrap.*modal" Resources/Public/JavaScript/` | Native `<dialog>` API |
| `MailMessage->send()` removed | #108097 | `grep -rne "->send()" Classes/ Tests/` (filter for MailMessage) | Dispatch via Mailer service |
| HMAC algorithm SHA1 → SHA256 | #106307 | automatic via Rector | Rotate existing HMACs if persisted |
| `LoginProviderInterface::render()` → `modifyView()` | internal | `grep -rn "LoginProviderInterface" Classes/ Tests/` | Implement `modifyView()` |
| `composer.json` required in classic mode | #108310 | check presence in project root | Create `composer.json` with extension autoload |
| CSS/JS concat & compression removed | #108055 | `grep -rn "concatenateCss\|concatenateJs\|compressCss\|compressJs" Configuration/TypoScript/` | Use build tools (webpack/vite) |
| Frontend HTTP compression removed | #107943 | check TypoScript `config.compressionLevel` | Delegate to web server (nginx/Apache) |
| Extbase `ActionController->view` typed | #105377 | — | Type-check any custom controller overrides |

### A docblock `@Validate` is silently dropped (#107229)

The breaker table greps for `@Extbase\Annotation`. A docblock validator rarely matches that: the common forms are `@Validate(...)` (via `use TYPO3\CMS\Extbase\Annotation\Validate;`), `@Extbase\Validate(...)` (via `use TYPO3\CMS\Extbase\Annotation as Extbase;`), and the fully-qualified `@TYPO3\CMS\Extbase\Annotation\Validate(...)`. On v14 `ClassSchema` reads validators from the `#[Validate]` **attribute** only (via `getAttributes()`), so a docblock `@Validate` is not evaluated and raises no error. An access or opt-out validator written that way **fails open**: the action runs with the argument unvalidated.

`@IgnoreValidation` is not a validator — it suppresses validation of one argument. Dropped on v14, the argument is validated normally again, so a value that used to be accepted may now be rejected. That is a fail-closed break, not a hole, but it needs the same conversion to the attribute.

Grep for the annotation in all three forms, including a namespace prefix:

```bash
grep -rnE '@([A-Za-z0-9_]+\\)*(Validate|IgnoreValidation)\(' Classes/
```

For each hit, confirm the corresponding declaration also carries the `#[Validate]` / `#[IgnoreValidation]` attribute, and preserve the original target when converting — a property annotation maps to the property, a method-argument annotation to the parameter. If only the docblock is present, convert it (a sibling declaration usually already uses the attribute). Seen on cleverreach: `optoutSubmitAction()` kept a docblock `@Validate`, so on v14 its opt-out validator never ran while the sibling `optinSubmitAction()` (attribute) was fine.

### A CType migration orphans TypoScript references, silently

`ExtensionUtility::configurePlugin()` with `PLUGIN_TYPE_CONTENT_ELEMENT`
registers the plugin under `tt_content.<extension>_<plugin>`. Anything that
still says `tt_content.list.20.<extension>_<plugin>` — a JSON or RSS page type,
a custom `PAGE` object, another extension's override — now points at a path
that does not exist.

That is not an error. `ContentObjectRenderer::mergeTSRef()` keeps the value of
the deepest segment that *does* exist, so the reference resolves to
`tt_content.list`, which fluid_styled_content defines as `=< lib.contentElement`
— a `FLUIDTEMPLATE`. The page type then renders the site's default template
instead of the plugin, with no log entry.

Search beyond the extension being upgraded: the reference is often in a
sitepackage or a sibling extension, not next to the registration. On
extensions.typo3.org a page type did this for five months, from the CType
migration on 2026-04-01 until someone read the response on 2026-09-14.

### The `list_type` → `CType` wizard needs `typo3/cms-install` in `require` on 13.4

An extension for `^13.4 || ^14.3` migrates existing plugin records with a
wizard that extends `AbstractListTypeToCTypeUpdate` and carries
`#[UpgradeWizard]`. On 13.4 both exist only in `typo3/cms-install`
(`TYPO3\CMS\Install\Updates\…`, `TYPO3\CMS\Install\Attribute\…`). On 14.3
the class is `TYPO3\CMS\Core\Upgrades\AbstractListTypeToCTypeUpdate`, and
the `Install` names are deprecated aliases in `cms-core`, removed in v15.

So `typo3/cms-install: ^13.4 || ^14.3` belongs in `require`, not
`require-dev`: Composer does not install a dependency's `require-dev`, and
on a 13.4 site without the package the wizard's parent class does not exist
while the service scan of `Classes/` still finds the wizard, so the class
cannot load and the migration cannot run. A 14-only extension extends the
`Core` class and needs no `cms-install`. Seen on
[lufox-digital/t3x-nr-saml-auth#135](https://github.com/lufox-digital/t3x-nr-saml-auth/pull/135),
where CodeRabbit found it after the push.

When the previous extension line supports 12.4 + 13.4 and the new one
13.4 + 14.3, a 12.4 site cannot take the new release in one step. The
migration guide orders it: TYPO3 12.4 → 13.4 with the old extension, then
the new extension and its wizard, then TYPO3 14.3.

### v14.x deprecations (still callable, removed in v15.0)

These are **not** v14.0 breakers — code keeps working — but you should migrate to silence deprecation notices and prepare for v15.

| Change | Forge / Source | Search | Fix |
|---|---|---|---|
| `GeneralUtility::getIndpEnv()` deprecated (v14.3) | `cms-core` v14.3 — `Classes/Utility/GeneralUtility.php` `@deprecated` annotation | `grep -rn "GeneralUtility::getIndpEnv\|::getIndpEnv(" Classes/ Tests/ Configuration/` | `$request->getAttribute('normalizedParams')->getRemoteAddress()` etc. — see `api-changes.md` |

> ⚠️ **AI-assistant warning**: Don't trust Gemini Code Assist on `getIndpEnv()` deprecation timing. It has hallucinated v13.0 deprecation / v14.0 removal, and falsely claimed `NormalizedParams::createFromServerParams()` was removed in v14.0 in favour of a non-existent `NormalizedParamsFactory`. All three claims are wrong — verified false against `typo3/cms-core` v14.3.0 vendor source. Always grep the `@deprecated` annotation in `vendor/typo3/cms-core/` to confirm.

The migration is safe across **v12.4 + v13.4 + v14.3** without compatibility shims — `NormalizedParams` is in core since v9.4, `normalizedParams` request attribute since v10. Reference migration: [lufox-digital/t3x-nr-passkeys-be commit b2cfd8e](https://github.com/lufox-digital/t3x-nr-passkeys-be/commit/b2cfd8e) (v14.3 upgrade [PR #57](https://github.com/lufox-digital/t3x-nr-passkeys-be/pull/57)).

### FAL / File handling

| Change | Forge | Fix |
|---|---|---|
| `AbstractFile::getIdentifier/setIdentifier()` removed | #101392 | Use concrete `File`/`Folder` methods |
| `rename/copyTo/moveTo` moved to `File` | #106427 | Cast to `File` before calling |
| `FileNameValidator` custom regex in ctor removed | #105733 | Configure via TypoScript/YAML |
| `Folder->getSubFolder()` throws | #105920 | Catch `FolderDoesNotExistException` |
| Metadata extractor registration | #107783 | Implement `MetadataExtractorInterface` + autoconfigure tag |
| Backend avatar provider registration | #107871 | Autoconfigure tag instead of `$GLOBALS` |
| `LocalPreviewHelper`, `LocalCropScaleMaskHelper` removed | #107403 | Core replacements |

### Cache

| Change | Forge | Fix |
|---|---|---|
| Cache interfaces strict-typed | #107315 | Match new signatures in custom backends |
| `AbstractBackend::__construct($context, $options)` → `__construct(array $options = [])` | #107315 | Drop `$context` parameter |
| `FreezableBackendInterface` removed | #107310 | Drop `isFrozen()`, `freeze()` |
| `CacheHashCalculator` public methods removed | #108277 | Use internal API |

### Backend / UI / JS

| Change | Forge | Fix |
|---|---|---|
| `@typo3/backend/document-save-actions.js` removed | — | Replaced in-core |
| `@typo3/backend/wizard.js` removed | — | New wizard API |
| `@typo3/t3editor/*` removed | — | Inline CodeMirror config |
| `@typo3/backend/page-tree/page-tree-element` removed | — | Use `@typo3/backend/tree/page-tree-element` |
| Button API reworked | #107884, #107823 | Use ComponentFactory |
| DocHeader MetaInformation deprecated | #107813 | New DocHeader API |
| Workspace Freeze Editing removed | #107323 | — |
| "Database Relations" module removed | #97151 | — |
| Reports interfaces reworked | #107791 | New submodule overview |

### Install / bootstrap

| Change | Forge | Impact |
|---|---|---|
| `typo3/install.php` removed → backend-route | #107536, #107537 | BC maintained; no change needed for most |
| `Environment::getComposerRootPath()` removed | #107482 | Inject composer root via DI |
| Extension title from `composer.json` | #108304 | Ensure `"description"` in `composer.json` |
| Install Tool now in backend routing | #107536 | Bookmarks/URLs may change |

---

## Expanded gotchas (v13 → v14)

The table above is the index. The sections below expand the entries that have surprised real upgrades.

### `LoginProviderInterface::modifyView()` — added in v14, two pitfalls

v14 added `modifyView(ViewInterface $view, ServerRequestInterface $request): void` alongside `render()`. Two things bite:

**1. The implementation must exist on v14, even if unused on v13.** Implementations conditional on a `class_exists()` check are too late — the interface contract is checked at class-load time. Just add the method and accept that v13 ignores it.

**2. `modifyView()` returns the template name as a RELATIVE path, not an `EXT:` path.** Returning `'EXT:my_ext/Resources/Private/Templates/Login/PasskeyLogin.html'` results in Fluid trying to resolve it as a template **name** (no file found). Return `'Login/PasskeyLogin'` and register the extension's template root path on the view:

```php
public function modifyView(ServerRequestInterface $request, ViewInterface $view): string
{
    if ($view instanceof FluidViewAdapter) {
        $view->getRenderingContext()->getTemplatePaths()->setTemplateRootPaths([
            'EXT:my_ext/Resources/Private/Templates/',
        ]);
    }
    return 'Login/PasskeyLogin'; // relative, no .html, no EXT: prefix
}
```

### `StandaloneView` removed — guard the test mocks too

> **Breaking #105377** — already in the table above.

The table covers production code. The hidden hit is in **tests**: `createMock(StandaloneView::class)` raises `Cannot use undefined class` when `StandaloneView` is missing under v14. Tests that need to run on the v12/v13/v14 matrix must guard:

```php
public function testRendersLoginScreen(): void
{
    if (!class_exists(\TYPO3\CMS\Fluid\View\StandaloneView::class)) {
        self::markTestSkipped('StandaloneView removed in TYPO3 v14');
    }
    $view = $this->createMock(\TYPO3\CMS\Fluid\View\StandaloneView::class);
    // ...
}
```

This is also why `dg/bypass-finals` alone doesn't help — bypass-finals strips `final`, but it cannot conjure a class that no longer exists.

### `ModifyPageLayoutOnLoginProviderSelectionEvent` — view parameter type drifts across versions

The event's view parameter type changes per major:

| TYPO3 | Type of `$view` |
|---|---|
| v12 | `StandaloneView` (concrete) |
| v13 | `StandaloneView \| ViewInterface` (union) |
| v14 | `ViewInterface` (StandaloneView removed) |

Cross-version event-listener tests cannot just `createMock(ViewInterface::class)` — on v12 the constructor type-hint rejects it. Detect the parameter type via reflection and mock the right one:

```php
$rc = new \ReflectionClass(ModifyPageLayoutOnLoginProviderSelectionEvent::class);
$paramType = $rc->getConstructor()->getParameters()[0]->getType();

$mockTarget = match (true) {
    $paramType instanceof \ReflectionUnionType,
    $paramType?->getName() === StandaloneView::class
        => StandaloneView::class,
    default => ViewInterface::class,
};
$view = $this->createMock($mockTarget);
```

### PHPStan v14 without `saschaegerer/phpstan-typo3`

`saschaegerer/phpstan-typo3` v2 supports v13 only — drop it on v12 **and** v14 CI runs. Without the extension, two ergonomic issues appear on the v14 build:

1. `GeneralUtility::getIndpEnv()` returns a union type rather than the narrow `string` the extension would have inferred — assignments to `string` properties trigger `assign.propertyType` errors. Migrate to `NormalizedParams` (see "v14.x deprecations" above) or annotate the call site.
2. Ignores written for v12 issues (e.g. `StandaloneView`, `Connection::PARAM_*` int-vs-enum) match nothing on v14 and trigger PHPStan's "ignored error not matched" warning.

**Fix** in `Build/phpstan.neon`:

```neon
parameters:
    # Don't fail on v12-only ignores when running against v14
    reportUnmatchedIgnoredErrors: false

    ignoreErrors:
        # v12-only — Connection::PARAM_* is int there, ParameterType enum on v13/v14
        - '~Parameter \\#2 \\$type of method .* expects .*, int given~'
        # v14-only — getIndpEnv() returns union; remove once migrated to NormalizedParams
        - '~Parameter .* of method .*::setRemoteAddress\(\) expects string, .* given~'
```

`phpstan/extension-installer` auto-loads any installed PHPStan extensions — once you remove `saschaegerer/phpstan-typo3` from the v12/v14 dev branches' `composer.json`, no manual `includes:` cleanup is needed.

### `AjaxRequest.withQueryArguments()` double-encodes on v14 — undocumented, JS-only

v14 rewired `withQueryArguments()` to use the new `UrlFactory.createSearchParams()` instead of v12/v13's `InputTransformer.toSearchParams()`, silently dropping a `decodeURI()` step that used to neutralize one layer of manual pre-encoding. Any extension JS calling `.withQueryArguments({ key: encodeURIComponent(value) })` — a common pattern for a FAL combined identifier (`storage:/path`) — breaks on v14 (double-encoded value, server-side resolution fails) while the identical code stays correct on v12/v13. Not listed in `Documentation/Changelog/14.0/` as a Breaking change. Full writeup with the fix and verification method: `api-traps.md`.

### `MultiStepWizard` can render its first slide empty on v14 — a race in the core

With the native-`<dialog>` modal (#107443), `ModalElement.firstUpdated()` is `this.showModal(), this.callback && this.callback(this)`. `showModal()` is `async` and first awaits a `requestAnimationFrame`; only after that does it fire `typo3-modal-show`, and only that event's listener assigns the opening modal to `Modal.currentModal`. The callback therefore runs one frame earlier. `MultiStepWizard.initializeEvents()` ends with `Modal.currentModal.addEventListener('typo3-modal-hidden', …)`, reading a property the core has not set yet. Whether it throws depends on a race (the module imports in the callback against the frame). Read at v14.3.10 (`modal.js`, `multi-step-wizard.js`); on v13.4 the modal is still the Bootstrap one and does not take this path.

The symptom is not the console error but what the throw skips: the rest of the callback, including `lockNextStep()` / `lockPrevStep()` and `runSlideCallback()` for slide 0. A wizard whose first slide is built in its slide callback opens with that step empty, which reads as "the form does not render", not as a JS error.

Workaround in extension code: right after `MultiStepWizard.show()`, set `Modal.currentModal` yourself when it is not set: it is `null` before the first modal and `undefined` after the last open modal was closed (the `typo3-modal-hide` handler assigns `this.instances[s-1]`), so test for both. `generate()` has already attached the element to the DOM synchronously, and `typo3-modal-show` later overwrites the property with the same element. Query `document`, not `top.document`: `modal.js` attaches to the document of its own realm, and an eagerly evaluated `top.document` throws mid-open on a foreign origin.

Do not claim a regression test for it: the race could not be forced in CI (opening twice, pre-importing the module — both green on the same 14.3.6). A test that says it guards this is a green no-op. The real fix belongs in the core: `initializeEvents()` already holds the modal element in its first line (`$carousel.closest('.modal')`) and need not read the singleton.

Core status: still unfixed on the `14.3` branch as of `f6393f9294` (2026-11-07): `modal.ts` assigns the opening modal to `Modal.currentModal` only in the `typo3-modal-show` listener, and `multi-step-wizard.ts` line 321 still reads it. On `main` (v15), `62ebef805b` (`[!!!][TASK] Remove jQuery`, #109998) removed `@typo3/backend/multi-step-wizard.js` without a deprecation phase, so a core fix can only target 14.3. An extension using `MultiStepWizard` needs a replacement before v15; `Breaking-109998-RemovedJQuery.rst` offers none and says to bring an own wizard or copy the removed module together with a bundled jQuery.

---

## Dual-version compatibility guards

If supporting v13 + v14:

```php
use TYPO3\CMS\Core\Utility\GeneralUtility;

// HashService shim
if (class_exists(\TYPO3\CMS\Core\Crypto\HashService::class)) {
    $hash = GeneralUtility::makeInstance(\TYPO3\CMS\Core\Crypto\HashService::class);
} else {
    $hash = GeneralUtility::makeInstance(\TYPO3\CMS\Extbase\Security\Cryptography\HashService::class);
}

// Icon sizes — IconSize::SMALL fatals on v13 if referenced unguarded.
// Use class_exists() on the enum, not the `?? fallback` pattern.
$iconSize = class_exists(\TYPO3\CMS\Core\Imaging\IconSize::class)
    ? \TYPO3\CMS\Core\Imaging\IconSize::SMALL
    : 'small';
$icon = $iconFactory->getIcon('name', $iconSize);
```

**PHP attributes on v13+v14 dual code** — do NOT guard `use` / `#[…]` at runtime (attributes are declarative; `class_exists()` on a use statement is a no-op). Options:

- Don't add the v14-only attribute on dual-version code paths; accept missing progressive enhancement on v13.
- Ship polyfill stub classes for v13 that declare `Authorize` / `RateLimit` as no-op `#[\Attribute]` — see `typo3-conformance-skill` `references/v13-v14-dual-compatibility.md` for the full pattern.
- Branch the controller: two concrete classes, one with attributes, selected via service factory based on `(new Typo3Version())->getMajorVersion()`.

See `dual-compatibility.md` for the full v12+v13 matrix; the typo3-conformance-skill repo ships `references/v13-v14-dual-compatibility.md` with the v13+v14 variant and the polyfill-stub example.

---

## Composer dependencies (v14-only dev toolkit)

```json
{
    "require-dev": {
        "a9f/typo3-fractor": "^0.4",
        "friendsofphp/php-cs-fixer": "^3.88",
        "phpstan/phpstan": "^2.1",
        "phpstan/phpstan-deprecation-rules": "^2.0",
        "phpstan/phpstan-phpunit": "^2.0",
        "phpunit/phpunit": "^11.2.5 || ^12.1.2 || ^13.0.2",
        "rector/rector": "^2.0",
        "ssch/typo3-rector": "^3.0",
        "typo3/testing-framework": "^9.5"
    }
}
```

Notes:
- `typo3/testing-framework:^9.5` covers **both v13 and v14** cores — a single branch, no matrix split.
- PHPUnit constraint mirrors what testing-framework 9.5.0 accepts: `^11.2.5 || ^12.1.2 || ^13.0.2`.
- Symfony components are pulled transitively (`^7.3` by core); no explicit `require` needed unless you depend on a specific component.

---

## Fractor v14 rule highlights

`a9f/typo3-fractor` handles non-PHP migrations:

- `composer.json` normalization (schema + metadata from `ext_emconf.php`)
- `.htaccess` template refresh (#105244)
- TypoScript: `<INCLUDE_TYPOSCRIPT:>` → `@import`
- FlexForm XML cleanups
- `ext_tables.php` split into `Configuration/Backend/Modules.php` + `Routes.php` (prep for v15 removal, #109438)

Invoke:

```bash
vendor/bin/fractor process --dry-run
vendor/bin/fractor process
```

---

## Post-upgrade operational checks

### 1. Extension Scanner

Install Tool → Upgrade → Scan Extension Files. v14 matchers cover the #105377 umbrella + Fluid 5 + FAL + Cache interfaces.

### 2. Important #109585 — serialized credential data fix

**Scope:** Any site that ran **v14.2** (not 14.0, not 14.1).
**Action:** Run the v14.3 upgrade wizard (Install Tool → Upgrade → Upgrade Wizards). It unserializes `be_users.uc`/`user_settings`, strips password fields, re-serializes.
**When to skip:** Sites upgrading directly from v13 → v14.3.

### 3. HMAC rotation (for persisted HMACs)

SHA1 → SHA256 (#106307) may invalidate any HMACs you persisted in tables (e.g., one-time tokens in custom extensions). If applicable, force regeneration at first use after upgrade.

---

## Upgrade smoke tests

```bash
# Composer sanity
composer validate --strict
composer why typo3/cms-core

# No deprecated v13 code paths
vendor/bin/phpstan analyse --level=8 Classes/
vendor/bin/rector process --dry-run

# Fluid templates
vendor/bin/fluid analyze Resources/Private/

# No removed APIs remain
grep -rnE "HashService|->findBy[A-Z]|GLOBALS\[.TSFE.\]|StandaloneView|renderStatic|subtype_value_field|control\\.searchFields" Classes/ Tests/ Configuration/
```

---

## Release notes template (after upgrade)

```markdown
## Breaking changes

- Dropped TYPO3 v12 support. Minimum TYPO3 version is now **13.4 LTS**; v14.3 LTS is supported.
- Dropped PHP 8.1 support. Minimum PHP is **8.2**.
- Removed all uses of `Extbase\Security\Cryptography\HashService` — tokens issued before this release are invalidated.
- TypoScript `<INCLUDE_TYPOSCRIPT:>` replaced with `@import`.

## Migration notes

- If upgrading from v1.x (v12-compatible), run `vendor/bin/rector process` before deploying.
- Site settings are now delivered via Site Sets (`Configuration/Sets/`) — migrate from `Configuration/TypoScript/constants.typoscript` if not already done.
```

See also:
- `api-changes.md` — detailed v13→v14 API migration patterns
- `third-party-dependency-upgrades.md` — Symfony 7.3 / Doctrine DBAL 4 / Fluid 5 / CKE 47 bump notes
- `verification.md` — success criteria
- TYPO3 Core Changelog 14.0–14.3: <https://docs.typo3.org/c/typo3/cms-core/main/en-us/Changelog-14.html>

## SingletonInterface deprecation (TYPO3 v14)

`TYPO3\CMS\Core\SingletonInterface` is deprecated in v14. Code keeps working in v14.x, but every implementer needs a migration plan before v15. The replacement is the Symfony DI container's default behaviour: services declared in `Configuration/Services.yaml` are shared by default, so `shared: true` (or simply omitting `shared: false`) gives you the same one-instance-per-request semantics without the marker interface. Drop `implements SingletonInterface`, configure the service explicitly when its scope is non-trivial, and let the container manage the lifetime.

The one common exception is classes registered through `GeneralUtility::setSingletonInstance()` in test fixtures — those rely on the static singleton registry, not the DI container, so the interface may need to stay until the test setup is refactored to use container overrides (`$this->getContainer()->set(...)` in functional tests, or proper service mocks in unit tests). The checkpoints surface this:

- **TU-54** (mechanical) — flags any `SingletonInterface` reference under `Classes/` or `src/`.
- **TU-55** (LLM review) — reviews each occurrence and proposes the DI-scoping migration, accounting for the test-fixture exception.
