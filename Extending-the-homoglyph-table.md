<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Extending the Homoglyph Table</h1>
<p>The <code>AddressAnnotator</code> uses a built-in homoglyph table to flag Unicode characters that are visually indistinguishable from ASCII equivalents — a common technique in phishing and spoofing attacks. A Cyrillic <code>а</code> (U+0430) looks identical to a Latin <code>a</code> (U+0061) in most fonts, for example.</p>
<p>The current table is intentionally partial. It covers high-priority confusables from <a href="https://www.unicode.org/reports/tr39/#confusables">Unicode TR39</a> — primarily Cyrillic, Greek, and Latin Extended lookalikes — but the full TR39 list contains thousands of entries. PRs adding new entries are welcome.</p>
<hr>
<h2>How the Table Works</h2>
<p>The table is a <code>IReadOnlyDictionary&lt;int, char&gt;</code> mapping Unicode code points (as <code>int</code>) to their visually similar ASCII characters (as <code>char</code>):</p>
<pre><code class="language-csharp">private static readonly IReadOnlyDictionary&lt;int, char&gt; Homoglyphs =
    new Dictionary&lt;int, char&gt;
    {
        // Cyrillic
        [0x0430] = 'a', // а → a
        [0x0435] = 'e', // е → e
        // ...
    };
</code></pre>
<p>When <code>AddressAnnotator</code> encounters a non-ASCII character, it checks this table. If a match is found, the resulting <code>CharacterToken</code> has:</p>
<ul>
<li><code>HomoglyphOf</code> set to the ASCII character it resembles</li>
<li><code>IsSuspicious = true</code></li>
</ul>
<p>The parent <code>AddressPartAnnotation</code> will then have <code>ContainsSuspiciousChars = true</code>.</p>
<hr>
<h2>Contribution Criteria</h2>
<p>To keep the table focused and useful, new entries should meet all of the following:</p>
<ol>
<li>
<p><strong>Visually indistinguishable in common fonts.</strong> The character must be plausibly confusable at normal reading size in fonts like Segoe UI, San Francisco, or Roboto — not just technically similar in Unicode metadata.</p>
</li>
<li>
<p><strong>Listed in <a href="https://unicode.org/Public/security/latest/confusables.txt">Unicode TR39 confusables</a>.</strong> This is the authoritative source. If a character is not in TR39, it should not be in this table.</p>
</li>
<li>
<p><strong>Maps to a single ASCII character.</strong> The table maps one Unicode code point to one ASCII char. Characters that are only confusable with multi-character ASCII sequences are out of scope.</p>
</li>
<li>
<p><strong>Relevant to email addresses or domain names.</strong> Characters that would never appear in a plausible email or domain spoofing attempt are low priority.</p>
</li>
</ol>
<hr>
<h2>How to Contribute</h2>
<ol>
<li>Fork the repository and create a branch from <code>main</code>.</li>
<li>Add your entries to the <code>Homoglyphs</code> dictionary in <code>AddressAnnotator.cs</code>. Entries are grouped by Unicode script block — add to the appropriate group or create a new one with a comment.</li>
<li>Include the Unicode character, its code point in hex, and its ASCII equivalent as a comment:
<pre><code class="language-csharp">[0x0581] = 'g', // Armenian կ → g
</code></pre></li>
<li>Add or update a unit test in the test project that verifies a <code>CharacterToken</code> with your new code point is flagged as suspicious with the correct <code>HomoglyphOf</code> value.</li>
<li>Open a PR against <code>main</code> with a brief description of the characters added and a link to their TR39 confusables entry.</li>
</ol>
<hr>
<h2>Current Table Coverage</h2>

Script block | Code points covered
-- | --
Cyrillic (U+0400–U+04FF) | U+0430 а, U+0435 е, U+043E о, U+0440 р, U+0441 с, U+0445 х, U+0443 у, U+0456 і
Greek (U+0370–U+03FF) | U+03BF ο, U+03B1 α, U+03B5 ε, U+03BD ν
Latin Extended (U+0080–U+024F) | U+00F6 ö, U+00FC ü, U+00E4 ä


<hr>
<h2>Full TR39 Reference</h2>
<p>The complete Unicode confusables list is available at:
<a href="https://unicode.org/Public/security/latest/confusables.txt">https://unicode.org/Public/security/latest/confusables.txt</a></p>
<p>The format is:</p>
<pre><code>&lt;source code point&gt; ;	&lt;target code point(s)&gt; ;	MA	# ( source char → target chars ) description
</code></pre>
<p>Focus on entries where the target is a single ASCII character in the range U+0021–U+007E.</p></body></html><!--EndFragment-->
</body>
</html># Extending the Homoglyph Table

The `AddressAnnotator` uses a built-in homoglyph table to flag Unicode characters that are visually indistinguishable from ASCII equivalents — a common technique in phishing and spoofing attacks. A Cyrillic `а` (U+0430) looks identical to a Latin `a` (U+0061) in most fonts, for example.

The current table is intentionally partial. It covers high-priority confusables from [[Unicode TR39](https://www.unicode.org/reports/tr39/#confusables)](https://www.unicode.org/reports/tr39/#confusables) — primarily Cyrillic, Greek, and Latin Extended lookalikes — but the full TR39 list contains thousands of entries. PRs adding new entries are welcome.

---

## How the Table Works

The table is a `IReadOnlyDictionary<int, char>` mapping Unicode code points (as `int`) to their visually similar ASCII characters (as `char`):

```csharp
private static readonly IReadOnlyDictionary<int, char> Homoglyphs =
    new Dictionary<int, char>
    {
        // Cyrillic
        [0x0430] = 'a', // а → a
        [0x0435] = 'e', // е → e
        // ...
    };
```

When `AddressAnnotator` encounters a non-ASCII character, it checks this table. If a match is found, the resulting `CharacterToken` has:

- `HomoglyphOf` set to the ASCII character it resembles
- `IsSuspicious = true`

The parent `AddressPartAnnotation` will then have `ContainsSuspiciousChars = true`.

---

## Contribution Criteria

To keep the table focused and useful, new entries should meet all of the following:

1. **Visually indistinguishable in common fonts.** The character must be plausibly confusable at normal reading size in fonts like Segoe UI, San Francisco, or Roboto — not just technically similar in Unicode metadata.

2. **Listed in [[Unicode TR39 confusables](https://unicode.org/Public/security/latest/confusables.txt)](https://unicode.org/Public/security/latest/confusables.txt).** This is the authoritative source. If a character is not in TR39, it should not be in this table.

3. **Maps to a single ASCII character.** The table maps one Unicode code point to one ASCII char. Characters that are only confusable with multi-character ASCII sequences are out of scope.

4. **Relevant to email addresses or domain names.** Characters that would never appear in a plausible email or domain spoofing attempt are low priority.

---

## How to Contribute

1. Fork the repository and create a branch from `main`.
2. Add your entries to the `Homoglyphs` dictionary in `AddressAnnotator.cs`. Entries are grouped by Unicode script block — add to the appropriate group or create a new one with a comment.
3. Include the Unicode character, its code point in hex, and its ASCII equivalent as a comment:
    ```csharp
    [0x0581] = 'g', // Armenian կ → g
    ```
4. Add or update a unit test in the test project that verifies a `CharacterToken` with your new code point is flagged as suspicious with the correct `HomoglyphOf` value.
5. Open a PR against `main` with a brief description of the characters added and a link to their TR39 confusables entry.

---

## Current Table Coverage

| Script block | Code points covered |
|---|---|
| Cyrillic (U+0400–U+04FF) | U+0430 `а`, U+0435 `е`, U+043E `о`, U+0440 `р`, U+0441 `с`, U+0445 `х`, U+0443 `у`, U+0456 `і` |
| Greek (U+0370–U+03FF) | U+03BF `ο`, U+03B1 `α`, U+03B5 `ε`, U+03BD `ν` |
| Latin Extended (U+0080–U+024F) | U+00F6 `ö`, U+00FC `ü`, U+00E4 `ä` |

---

## Full TR39 Reference

The complete Unicode confusables list is available at:
[https://unicode.org/Public/security/latest/confusables.txt](https://unicode.org/Public/security/latest/confusables.txt)

The format is:
```
<source code point> ;	<target code point(s)> ;	MA	# ( source char → target chars ) description
```

Focus on entries where the target is a single ASCII character in the range U+0021–U+007E.