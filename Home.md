# PHP Humanize Wiki

Welcome to the php-humanize wiki.

## Getting Started

- [Installation](Installation)
- [File Size](File-Size)
- [Data Rate](Data-Rate)
- [Ordinals](Ordinals)
- [Numbers](Numbers)
- [Duration](Duration)
- [Date Formatting](Date-Formatting)
- [Time Difference](Time-Difference)
- [Pluralization](Pluralization)
- [List Joining](List-Joining)
- [Text Truncation](Text-Truncation)

## Quick Example

```php
use Rjds\PhpHumanize\Humanizer;

$humanizer = new Humanizer();

echo $humanizer->fileSize(1536);      // 1.5 KB
echo $humanizer->dataRate(1048576);   // 1 MB/s
echo $humanizer->ordinal(21);         // 21st
echo $humanizer->readableDate(new DateTimeImmutable('2026-03-30')); // Monday 30 March 2026
echo $humanizer->truncate('The quick brown fox jumps over the lazy dog', 20); // The quick brown fox…
```

