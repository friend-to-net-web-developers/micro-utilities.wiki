<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Email Normalization Strategy Guide</h1>
<p><code>TryGetNormalizedValidPunyEmail</code> accepts a <code>TryGetNormalizedValidEmailStrategyEnum</code> flags value that controls what transformations are applied to an email address before it is validated and stored. Choosing the wrong combination for your use case can silently mangle legitimate addresses or fail to deduplicate equivalent ones.</p>
<p>This page explains what each flag does, which are safe to apply universally, and which are provider-specific.</p>
<hr>
<h2>The Flags</h2>

Flag | What it does
-- | --
ToLower | Lowercases the entire address using invariant culture
Trim | Strips leading and trailing whitespace
DropTag | Removes plus sub-addressing — foo+tag@example.com → foo@example.com
DropDot | Removes dots from the local part — first.last@example.com → firstlast@example.com


<blockquote>
<p><strong>Note:</strong> Provider behaviour can change. This table reflects known behaviour as of early 2026. If you discover a discrepancy, please <a href="https://github.com/friend-to-net-web-developers/micro-utilities/discussions">open a Discussion</a>.</p>
</blockquote>
<hr>
<h2>Understanding <code>DropTag</code></h2>
<p>Plus sub-addressing (<code>foo+tag@example.com</code>) is a convention where the portion of the local part after <code>+</code> is used as a label or filter tag. The mail server delivers to <code>foo@example.com</code> and ignores the tag.</p>
<p>Providers that support it treat <code>foo+anything@example.com</code> as equivalent to <code>foo@example.com</code>. Normalizing with <code>DropTag</code> means both addresses map to the same canonical form in your database, which is usually what you want for deduplication and login.</p>
<p><strong>Do not use <code>DropTag</code> for providers where <code>+</code> is not a sub-address delimiter.</strong> Fastmail, for example, uses <code>+</code> differently — stripping it will produce an address that does not route correctly.</p>
<hr>
<h2>Understanding <code>DropDot</code></h2>
<p>Gmail ignores dots in the local part entirely — <code>first.last@gmail.com</code>, <code>firstlast@gmail.com</code>, and <code>f.i.r.s.t.l.a.s.t@gmail.com</code> all deliver to the same inbox. Normalizing with <code>DropDot</code> means all of these map to the same canonical form.</p>
<p><strong>This is Gmail-specific behaviour.</strong> For any other provider, dots in the local part are significant. <code>first.last@fastmail.com</code> and <code>firstlast@fastmail.com</code> are different addresses.</p>
<hr>
<h2>Recommended Strategy by Use Case</h2>
<p><strong>You don't know which provider your users are on (the common case):</strong></p>
<pre><code class="language-csharp">TryGetNormalizedValidEmailStrategyEnum.LowerAndTrim
</code></pre>
<p>Safe for all providers. Does not risk mangling addresses. Trade-off: <code>foo+tag@gmail.com</code> and <code>foo@gmail.com</code> will be stored as distinct addresses even though Gmail treats them as equivalent.</p>
<p><strong>You are building a Gmail-only or Google Workspace-only system:</strong></p>
<pre><code class="language-csharp">TryGetNormalizedValidEmailStrategyEnum.All
</code></pre>
<p>Applies all four transformations. Produces the most deduplicated canonical form.</p>
<p><strong>You want to deduplicate plus-tags across common providers (Gmail, Outlook, iCloud, Yahoo) but not risk breaking Fastmail/ProtonMail users:</strong></p>
<pre><code class="language-csharp">TryGetNormalizedValidEmailStrategyEnum.LowerAndTrimAndDropTag
</code></pre>
<p>Strips tags where supported, does not touch dots.</p>
<p><strong>You need to skip TLD validation (internal tools, custom domains):</strong></p>
<p>Pass <code>skipInternalValidation: true</code> to the method alongside whichever strategy flags apply:</p>
<pre><code class="language-csharp">Utilities.Email.TryGetNormalizedValidPunyEmail(
    "admin@internal",
    TryGetNormalizedValidEmailStrategyEnum.LowerAndTrim,
    out var result,
    out _,
    skipInternalValidation: true);
</code></pre>
<hr>
<h2>A Note on Punycode Output</h2>
<p>Regardless of which strategy flags you use, <code>TryGetNormalizedValidPunyEmail</code> always normalizes the domain to both its Punycode and Unicode canonical forms. This happens unconditionally — it is not a strategy flag.</p>
<p>The returned <code>PunyUniResult</code> gives you both:</p>
<pre><code class="language-csharp">punyResult.Unicode  // "user@münchen.de"    — for display
punyResult.Punycode // "user@xn--mnchen-3ya.de" — for storage and comparison
</code></pre>
<p>Store the Punycode form. Display the Unicode form. Comparing Punycode strings is safe with a simple <code>==</code> because the encoding is canonical.</p></body></html><!--EndFragment-->
</body>
</html># Email Normalization Strategy Guide

`TryGetNormalizedValidPunyEmail` accepts a `TryGetNormalizedValidEmailStrategyEnum` flags value that controls what transformations are applied to an email address before it is validated and stored. Choosing the wrong combination for your use case can silently mangle legitimate addresses or fail to deduplicate equivalent ones.

This page explains what each flag does, which are safe to apply universally, and which are provider-specific.

---

## The Flags

| Flag | What it does |
|---|---|
| `ToLower` | Lowercases the entire address using invariant culture |
| `Trim` | Strips leading and trailing whitespace |
| `DropTag` | Removes plus sub-addressing — `foo+tag@example.com` → `foo@example.com` |
| `DropDot` | Removes dots from the local part — `first.last@example.com` → `firstlast@example.com` |

Pre-built combinations are also available on the enum: `All`, `LowerAndTrim`, `LowerAndDropTag`, `LowerAndDropDot`, `LowerAndTrimAndDropTag`, `LowerAndTrimAndDropDot`, `LowerAndDropTagAndDropDot`, `TrimAndDropTag`, `TrimAndDropDot`, `TrimAndDropDotAndDropTag`, `DropTagAndDropDot`.

---

## Which Flags Are Safe Universally

**`ToLower` and `Trim` are safe to apply to any email address from any provider.**

RFC 5321 technically defines local parts as case-sensitive, meaning `User@example.com` and `user@example.com` are distinct addresses. In practice, virtually every mail server treats them as equivalent and nearly all identity systems normalize to lowercase. Using `ToLower` is the right call for storage and deduplication in almost every scenario.

`Trim` is purely defensive — `MailAddress.TryCreate` will usually reject whitespace-padded input anyway, but it costs nothing and removes one class of user error.

**`DropTag` and `DropDot` are provider-specific and should not be applied universally.**

---

## Provider Reference

| Provider | `ToLower` | `Trim` | `DropTag` | `DropDot` |
|---|---|---|---|---|
| Gmail | ✓ | ✓ | ✓ | ✓ |
| Google Workspace | ✓ | ✓ | ✓ | ✓ |
| Fastmail | ✓ | ✓ | ✗ | ✗ |
| ProtonMail | ✓ | ✓ | ✗ | ✗ |
| Outlook / Hotmail | ✓ | ✓ | ✓ | ✗ |
| iCloud | ✓ | ✓ | ✓ | ✗ |
| Yahoo | ✓ | ✓ | ✓ | ✗ |
| Generic SMTP | ✓ | ✓ | ✗ | ✗ |

> **Note:** Provider behaviour can change. This table reflects known behaviour as of early 2026. If you discover a discrepancy, please [[open a Discussion](https://github.com/friend-to-net-web-developers/micro-utilities/discussions)](https://github.com/friend-to-net-web-developers/micro-utilities/discussions).

---

## Understanding `DropTag`

Plus sub-addressing (`foo+tag@example.com`) is a convention where the portion of the local part after `+` is used as a label or filter tag. The mail server delivers to `foo@example.com` and ignores the tag.

Providers that support it treat `foo+anything@example.com` as equivalent to `foo@example.com`. Normalizing with `DropTag` means both addresses map to the same canonical form in your database, which is usually what you want for deduplication and login.

**Do not use `DropTag` for providers where `+` is not a sub-address delimiter.** Fastmail, for example, uses `+` differently — stripping it will produce an address that does not route correctly.

---

## Understanding `DropDot`

Gmail ignores dots in the local part entirely — `first.last@gmail.com`, `firstlast@gmail.com`, and `f.i.r.s.t.l.a.s.t@gmail.com` all deliver to the same inbox. Normalizing with `DropDot` means all of these map to the same canonical form.

**This is Gmail-specific behaviour.** For any other provider, dots in the local part are significant. `first.last@fastmail.com` and `firstlast@fastmail.com` are different addresses.

---

## Recommended Strategy by Use Case

**You don't know which provider your users are on (the common case):**

```csharp
TryGetNormalizedValidEmailStrategyEnum.LowerAndTrim
```

Safe for all providers. Does not risk mangling addresses. Trade-off: `foo+tag@gmail.com` and `foo@gmail.com` will be stored as distinct addresses even though Gmail treats them as equivalent.

**You are building a Gmail-only or Google Workspace-only system:**

```csharp
TryGetNormalizedValidEmailStrategyEnum.All
```

Applies all four transformations. Produces the most deduplicated canonical form.

**You want to deduplicate plus-tags across common providers (Gmail, Outlook, iCloud, Yahoo) but not risk breaking Fastmail/ProtonMail users:**

```csharp
TryGetNormalizedValidEmailStrategyEnum.LowerAndTrimAndDropTag
```

Strips tags where supported, does not touch dots.

**You need to skip TLD validation (internal tools, custom domains):**

Pass `skipInternalValidation: true` to the method alongside whichever strategy flags apply:

```csharp
Utilities.Email.TryGetNormalizedValidPunyEmail(
    "admin@internal",
    TryGetNormalizedValidEmailStrategyEnum.LowerAndTrim,
    out var result,
    out _,
    skipInternalValidation: true);
```

---

## A Note on Punycode Output

Regardless of which strategy flags you use, `TryGetNormalizedValidPunyEmail` always normalizes the domain to both its Punycode and Unicode canonical forms. This happens unconditionally — it is not a strategy flag.

The returned `PunyUniResult` gives you both:

```csharp
punyResult.Unicode  // "user@münchen.de"    — for display
punyResult.Punycode // "user@xn--mnchen-3ya.de" — for storage and comparison
```

Store the Punycode form. Display the Unicode form. Comparing Punycode strings is safe with a simple `==` because the encoding is canonical.