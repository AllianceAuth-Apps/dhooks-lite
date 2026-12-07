<div align="center">

<h1>dhooks-lite</h1>

[![release](https://img.shields.io/pypi/v/dhooks-lite?label=release)](https://pypi.org/project/dhooks-lite/)
[![python](https://img.shields.io/pypi/pyversions/dhooks-lite)](https://pypi.org/project/dhooks-lite/)
[![CI/CD](https://github.com/AllianceAuth-Apps/dhooks-lite/actions/workflows/ci-cd.yaml/badge.svg)](https://github.com/AllianceAuth-Apps/dhooks-lite/actions/workflows/ci-cd.yaml)
[![codecov](https://codecov.io/github/AllianceAuth-Apps/dhooks-lite/graph/badge.svg?token=ZenRf0SHWP)](https://codecov.io/github/AllianceAuth-Apps/dhooks-lite)
[![docs](https://readthedocs.org/projects/dhooks-lite/badge/?version=stable)](https://dhooks-lite.readthedocs.io/en/stable/)
[![license](https://img.shields.io/badge/license-MIT-green)](https://github.com/AllianceAuth-Apps/dhooks-lite#MIT-1-ov-file)
[![chat](https://img.shields.io/discord/790364535294132234)](https://discord.gg/zmh52wnfvM)

Build and send Discord webhook messages with Python objects.

**[Documentation](https://dhooks-lite.readthedocs.io/en/stable/)** · **[API](https://dhooks-lite.readthedocs.io/en/stable/api.html)** · **[Discord](https://discord.gg/zmh52wnfvM)**

</div>

## Features

- **Python objects**: Immutable webhook and embed objects; embeds convert to and from dicts
- **Early checks**: Values are checked against Discord's limits before anything is sent
- **Auto-retry**: Retries on 502, 503 and 504 with backoff
- **Logging**: Uses Python's standard logging

## Quick start

```sh
pip install dhooks-lite
```

```python
from dhooks_lite import Webhook

hook = Webhook(DISCORD_WEBHOOK_URL)
hook.execute("Hello, World!")
```

![Hello World](https://i.imgur.com/t3mxMAJ.png)

More examples in the [documentation](https://dhooks-lite.readthedocs.io/en/stable/examples.html) and the [examples](https://github.com/AllianceAuth-Apps/dhooks-lite/tree/master/examples) folder.

## Used by

- [Freight](https://github.com/AllianceAuth-Apps/aa-freight)
- [Killtracker](https://github.com/AllianceAuth-Apps/aa-killtracker)
- [Structures](https://github.com/AllianceAuth-Apps/aa-structures)
- [Structure Timers](https://github.com/AllianceAuth-Apps/aa-structuretimers)

## Support & Contribution

For bugs and feature requests, please open an [issue](https://github.com/AllianceAuth-Apps/dhooks-lite/issues). For questions, join our [Discord](https://discord.gg/zmh52wnfvM) server.

Contributions are welcome! Please discuss your idea on Discord first.
