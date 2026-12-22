# pushikoo-getter-skland

Getter for the feed of a [Skland](https://www.skland.com) account, for [Pushikoo](https://github.com/Pushikoo/Pushikoo) 0.x.

The plugin is a Python package loaded by the 0.x host through [pushikoo-interface](https://github.com/Pushikoo/pushikoo-interface). It has not been ported to the HTTP protocol and does not run on Pushikoo 1.x.

## Configuration

| Scope | Field | Default | Meaning |
|---|---|---|---|
| Plugin | `page_size_min`, `page_size_max` | `5`, `11` | Range from which the page size of each feed request is chosen at random |
| Instance | `phone`, `password` | empty | Hypergryph account |

## Messages

Each article is one message with title, author, time, link and, if available, the location of the author. The text includes mentions, links and Bilibili video addresses. Images are included, animated images are not.

## Development

The packages `hypergryph-api` and `skland-api` come from a private index:

```sh
uv sync --extra dev --extra-index-url https://<credentials>@pypi.evative7.host/simple/
uv run pytest
```

A `vX.Y.Z` tag publishes the package to PyPI and creates a GitHub release.
