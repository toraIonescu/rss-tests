# Malformed podcast RSS feeds — test fixtures

`00-valid-baseline.xml` is the valid reference feed; every other file is derived from it with a single problem (or a small group of related problems).

| File | Category | What is malformed | Expected behavior |
|---|---|---|---|
| `01-unclosed-tag.xml` | XML | The <title> tag in the first item is never closed. | Parse error (XML not well-formed) |
| `02-mismatched-tags.xml` | XML | <description> is opened but closed with </summary>. | Parse error (mismatched tag) |
| `03-unescaped-ampersand.xml` | XML | Unescaped & in the channel title ("Tech & Talk"). | Parse error (invalid entity / not well-formed) |
| `04-unescaped-less-than.xml` | XML | Unescaped < in the channel description ("a < b"). | Parse error |
| `05-unclosed-cdata.xml` | XML | CDATA section in content:encoded with no closing ]]>. | Parse error (unterminated CDATA) |
| `06-truncated.xml` | XML | File cut off halfway (interrupted download); item/channel/rss are never closed. | Parse error (unexpected EOF) |
| `07-empty-file.xml` | XML | Completely empty file (0 bytes). | Parse error / 'empty feed' handled gracefully |
| `08-whitespace-only.xml` | XML | Only spaces and newlines, no XML content. | Parse error (no root element) |
| `09-text-before-declaration.xml` | XML | Text before the <?xml ...?> declaration (e.g. a PHP warning in the output). | Parse error (XML declaration not at start) |
| `10-two-root-elements.xml` | XML | Two <rss> root elements (feed concatenated twice). | Parse error (junk after document element) |
| `11-duplicate-attribute.xml` | XML | The url attribute appears twice on the same <enclosure>. | Parse error (duplicate attribute) |
| `12-undefined-entity.xml` | XML | HTML entities not defined in XML: &nbsp; and &copy;. | Parse error (undefined entity) |
| `13-undeclared-namespace.xml` | XML / Namespace | itunes:* tags are used but xmlns:itunes is missing on <rss>. | Parse error (unbound prefix) in namespace-aware parsers |
| `14-control-characters.xml` | XML / Encoding | Control characters invalid in XML 1.0 (\x00, \x0B, \x1F) in an episode description. | Parse error (invalid character) |
| `15-encoding-mismatch-latin1.xml` | Encoding | Declared as UTF-8, but the bytes are Windows-1252/Latin-1 (é, ü, ï as single bytes). | Parse error (invalid UTF-8) or garbled characters |
| `16-invalid-utf8-bytes.xml` | Encoding | Invalid UTF-8 sequences (0xC3 0x28, 0xFF) in an episode title. | Parse error (invalid byte sequence) |
| `17-utf16-declared-utf8.xml` | Encoding | File saved as UTF-16 (with BOM) but the declaration says encoding="UTF-8". | Parse error or encoding conflict |
| `18-double-bom.xml` | Encoding | UTF-8 BOM duplicated at the start of the file (EF BB BF EF BB BF). | Parse error (content before XML declaration) |
| `19-html-instead-of-rss.xml` | Format | The server returns an HTML page (e.g. 404 / login page) instead of RSS. | Rejected: 'not an RSS feed' |
| `20-json-instead-of-rss.xml` | Format | JSON response (API error) instead of XML. | Parse error / rejected as not RSS |
| `21-atom-instead-of-rss.xml` | Format | Valid Atom feed (<feed>), not RSS 2.0. Tests whether it is rejected or explicitly supported. | Rejected or handled as Atom (product decision) |
| `22-wrong-root-element.xml` | RSS structure | Root element is <rdf> instead of <rss>, with a valid <channel> inside. | Rejected: missing <rss> root |
| `23-unsupported-rss-version.xml` | RSS structure | <rss version="3.0">, a version that does not exist. | Warning or rejected (unsupported version) |
| `24-missing-channel.xml` | RSS structure | No <channel>; the <item> elements sit directly under <rss>. | Rejected: missing channel |
| `25-multiple-channels.xml` | RSS structure | Two <channel> elements in the same <rss>. | Rejected or only the first channel used (product decision) |
| `26-missing-required-channel-fields.xml` | RSS structure | <channel> without <title>, <link> and <description> (required in RSS 2.0). | Validation error: missing required channel fields |
| `27-empty-channel-title.xml` | RSS structure | Channel title contains only whitespace (<title>   </title>). | Validation error: empty title |
| `28-no-items.xml` | RSS structure | Valid channel with no <item> at all (podcast with no episodes). | Handled gracefully: 0 episodes (no crash) |
| `29-item-without-title-and-description.xml` | RSS structure | Item with neither <title> nor <description> (RSS requires at least one). | Validation error or item skipped |
| `30-item-outside-channel.xml` | RSS structure | An <item> placed after </channel>, directly under <rss>. | Item ignored or validation error |
| `31-item-missing-enclosure.xml` | Podcast / Enclosure | Episode 2 has no <enclosure> (no audio file). | Item skipped / warning 'episode without media' |
| `32-enclosure-missing-attributes.xml` | Podcast / Enclosure | Ep1: <enclosure> without url. Ep2: without length and type. | Validation error per item |
| `33-enclosure-invalid-url.xml` | Podcast / Enclosure | Invalid URLs: relative (/media/ep1.mp3), containing spaces, ftp:// scheme, javascript:. | Validation error: invalid/unsupported URL |
| `34-enclosure-bad-length.xml` | Podcast / Enclosure | Invalid length: negative (-500), text ("big"), decimal (12.5), empty. | Validation error or fallback to 0 |
| `35-enclosure-wrong-mime.xml` | Podcast / Enclosure | Wrong/unknown type: text/html, audio/mp3 (non-standard), "mp3", image/jpeg. | Warning / reject unsupported media type |
| `36-multiple-enclosures.xml` | Podcast / Enclosure | One item with 2 <enclosure> elements (RSS allows at most one). | Use the first + warning, or validation error |
| `37-invalid-pubdate.xml` | Podcast / Date | pubDate in invalid formats: ISO 8601, "yesterday", 31 Feb, wrong day-of-week format. | Validation error or fallback; no crash when sorting |
| `38-future-pubdate.xml` | Podcast / Date | pubDate far in the future (2099) and very old (1900). | Warning / episode hidden until date (product decision) |
| `39-invalid-itunes-duration.xml` | Podcast / iTunes | Invalid itunes:duration: "abc", "-120", "1:75:99", "", "45 min". | Null duration / warning, no crash |
| `40-invalid-itunes-explicit.xml` | Podcast / iTunes | itunes:explicit with an invalid value ("maybe"); valid values are true/false (or legacy yes/no/clean). | Validation error or default to false |
| `41-itunes-image-invalid.xml` | Podcast / iTunes | Channel itunes:image without href; an episode itunes:image with a non-image URL (.txt). | Warning: missing/invalid artwork |
| `42-itunes-category-invalid.xml` | Podcast / iTunes | Non-existent itunes:category ("Cooking Robots") and a category without the text attribute. | Warning / category ignored |
| `43-duplicate-guids.xml` | Podcast / GUID | Three different episodes with the same <guid> (ep-1). | Dedup / warning; make sure episodes are not overwritten |
| `44-missing-guid.xml` | Podcast / GUID | No episode has a <guid>. | Fallback (e.g. enclosure URL as ID) or warning (product decision) |
| `45-invalid-language.xml` | Podcast / Metadata | Invalid <language>: "english" instead of an ISO code (en / en-us). | Warning / fallback |
| `46-html-in-title.xml` | Podcast / Metadata | Title with escaped HTML (&lt;b&gt;, &lt;script&gt;): valid XML, but dangerous when rendered. | Text sanitized / shown as text, not executed |
| `47-entity-expansion.xml` | Security / DTD | DOCTYPE with nested entities (exponential expansion, reduced to ~10^4 characters). Checks that DTD/entity expansion is disabled or limited. | Rejected (DTD not allowed) or expansion blocked |
| `48-external-entity.xml` | Security / DTD | DOCTYPE with an external (SYSTEM) entity pointing to a non-existent URL. The parser must not resolve it (XXE). | Rejected or entity not resolved; no network request |
