# ios-package-directory

Swift Package Manager choices for a local-first reading list.

**Developer preview · MIT**

## Choose a starting point

- [SwiftSoup](https://github.com/scinfu/SwiftSoup) — Parse headings and canonical links from an HTML fixture.
- [Nuke](https://github.com/kean/Nuke) — Manage thumbnail resizing and cancellation when cells are recycled.
- [SQLite.swift](https://github.com/stephencelis/SQLite.swift) — Persist normalized bookmark keys and index titles for offline queries.
- [swift-collections](https://github.com/apple/swift-collections) — Keep a bounded recent-items deque without shifting a large array.
- [swift-dependencies](https://github.com/pointfreeco/swift-dependencies) — Swap clocks and network loaders for deterministic tests.

## Try it

Fetch a mock page twice, save one item and search offline. Compare normalized URLs with raw input to avoid duplicate bookmarks. Remove a saved entry and verify that the image cache can be cleared independently.

Search the [catalog](resources.json) with Python 3. Tests check local links and filtering. Verify compatibility, license and availability upstream before adopting.

## Check locally

```sh
python3 -m unittest
python3 search.py 'SwiftSoup'
```

See [next steps](ROADMAP.md) and [contribution guidance](CONTRIBUTING.md).
