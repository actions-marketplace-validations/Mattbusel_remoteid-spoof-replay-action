# Remote ID spoof replay

Replay Remote ID spoofer and real captures through your receiver; fail when it shows a spoofed drone as real.

This repository is the GitHub Marketplace listing for [Mattbusel/remoteid](https://github.com/Mattbusel/remoteid). It forwards every input and output to that action unchanged.

## Usage

```yaml
steps:
  - uses: actions/checkout@v4
  - uses: Mattbusel/remoteid-spoof-replay-action@v1
```

## Inputs

| Input | Description | Required |
| --- | --- | --- |
| `receiver` | Command that reads one capture ({capture} is replaced by its path) and prints one JSON object per transmitter it shows, for example {"mac": "...", "uas_id": "...", "verdict": "spoofed"}. A line with no verdict counts as accepted. Empty: remoteid itself is the receiver. | no |
| `link` | Captures to replay, wifi, ble or all. | no |
| `args` | More remoteid-replay options, for example "--legit field.pcap --fail-on-missed". | no |
| `version` | remoteid version that provides remoteid-replay, or "local" to use the remoteid-replay already on PATH. | no |

Full documentation: https://github.com/Mattbusel/remoteid

## Paid tier

UAS Pro: Remote ID fusion, spoofing detection, FAA airspace alerts and MISB KLV repair: https://uas.tensorust.com/?src=gh-marketplace

License: MIT.
