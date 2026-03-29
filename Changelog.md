# Changelog

All notable changes to this library are documented here, newest first.

---

## 2.0.0

**Target framework: .NET 10 only.**

### Breaking Changes

- **`YoutubeThumbnailEnum` renamed to `YoutubeThumbnail`** — the `Enum` suffix implied a `System.Enum`. This type is a smart enum (type-safe class) and has been renamed accordingly.
- **`CharacterToken.IsEmailStructural` renamed to `IsStructural`** — the old name was inaccurate; the field applies to both email and URI structural characters.
- **`GetVariableName` and `GetClassName` now throw `ArgumentNullException` for null arguments** — previously returned `string.Empty` silently.
- **`BuildAbsoluteUrl` logic corrected** — the port-inclusion and port-exclusion branches were inverted in 1.x. If you were working around this bug, remove the workaround.
- **.NET 8 and .NET 9 support dropped** — .NET 10 is required.

### Bug Fixes

- **`EmailUsernameRegex`** — consecutive separator characters (e.g. `email..email@example.com`) were incorrectly accepted. Prohibited by RFC 5321 §4.1.2. Pattern restructured so any separator must be followed by at least one alphanumeric character or underscore.
- **`PunyUniResult.From`** — plain ASCII domains bypassed structural validation entirely. Inputs like `"not a domain!"` would produce a result with `IsSuspicious = false`. All domain forms now pass through `IdnMapping.GetAscii` for structural validation.
- **`PunyUniResult.From`** — bare `catch` replaced with `catch (ArgumentException)`. Unexpected exceptions are no longer swallowed as `Invalid` results.
- **`TryNormalizeAndPunycodeDomain`** — same bare `catch` fix as above.
- **`BuildUrl`** — `%5b%5d` bracket restoration was case-sensitive. `HttpUtility.UrlEncode` may produce either `%5b%5d` or `%5B%5D` depending on runtime. Replacement is now case-insensitive.
- **`PascalSplitRegex`** — consecutive uppercase runs (acronyms) were split incorrectly. `HTMLParser` produced `["H","T","M","L","Parser"]` instead of `["HTML","Parser"]`. Replaced with a two-condition lookahead/lookbehind pattern.
- **`AddressAnnotator`** — `+` was present in `EmailSpecialChars` as dead data. It is caught as `EmailStructural` before the set is consulted in email mode. Removed and documented.
- **Punycode label detection** — `xn--` check was case-sensitive. `XN--` labels would be misclassified as `PlainAscii`. Now uses `StringComparison.OrdinalIgnoreCase`.

### Improvements

- **`IsSameFormat`** — replaces the fragile `from.ToString() == targetType.ToString()` cross-enum comparison with an explicit switch expression.
- **`TitleCaseMinorWords`** — `string[]` replaced with `HashSet<string>` with `StringComparer.OrdinalIgnoreCase`. Lookup is now O(1).
- **`IdUtilities`** — `DefaultPrefix` short-circuit removed from prefix validation; the regex handles it correctly on its own.
- **`IdUtilities`** — prefix trimming made consistent across all overloads. Whitespace in a prefix is now a caller error rather than being silently trimmed.
- **`HtmlIdValueInternalRegex`** — single-character IDs (e.g. `"a"`) are now valid.
- **Private method naming** — `_camelCase` private static methods renamed to `PascalCase` across `AddressAnnotator` and `IdUtilities`, consistent with .NET conventions.
- **`strategy.HasFlag()`** — replaces manual bitwise checks throughout `EmailUtilities`.
- **`TryConvertTo` bare catch** — narrowed to `ArgumentException`.

### Documentation

- README rewritten for 2.0.0 with a migration guide, corrected examples, and notes on provider-specific email strategy behaviour, acronym casing, and homoglyph table coverage.
- XML docs expanded across all public methods and types, including `<exception>` tags, RFC references, and documentation of non-obvious behaviour.
- `TryGetValidIdDefaultStrategyEnum` XML docs added.
- `YoutubeThumbnail` documented as a smart enum with an explanation of the pattern.

---

## 1.6.1

Final 1.x release. See the [[GitHub Releases page](https://github.com/friend-to-net-web-developers/micro-utilities/releases)](https://github.com/friend-to-net-web-developers/micro-utilities/releases) for 1.x history.