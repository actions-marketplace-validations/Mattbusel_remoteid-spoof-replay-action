# Remote ID spoof replay

Test a receiver with the bundled spoof replay or compare two labeled PCAPs using the built-in detector.

Omit `mode` to keep the original behavior. Set `mode: captures` for the new workflow below.

## Remote ID receiver QA

Use separate captures with at least one track each. A flagged capture must flag every track. A clean capture must flag none. This tests the bundled detector against recorded data.

Copy [this runnable workflow](https://github.com/Mattbusel/remoteid-spoof-replay-action/blob/v1.1.0/examples/receiver-qa.yml) into `.github/workflows/receiver-qa.yml` on your default branch. Select **Run workflow** in Actions. The sample checks out two public captures. Remove the sample checkout’s `repository` and `ref` to use your own files. This mode verifies the Linux x64 binary against a pinned SHA-256 and runs without an API key. Remove the upload step before using private data.

```yaml
name: Remote ID receiver QA
on: [workflow_dispatch]
permissions:
  contents: read
jobs:
  receiver-qa:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@d23441a48e516b6c34aea4fa41551a30e30af803
        with:
          persist-credentials: false
      - uses: Mattbusel/remoteid-spoof-replay-action@v1.1.0
        id: check
        with:
          mode: captures
          flagged: 'tests/data/spoof/cdc_wifi_random3.pcap'
          clear: 'tests/data/odid_wifi_sample.pcap'
      - name: Save JSONL
        if: always() && steps.check.outputs.report != ''
        uses: actions/upload-artifact@ea165f8d65b6e75b540449e92b4886f43607fa02
        with:
          name: receiver-qa
          path: ${{ steps.check.outputs.report }}
          retention-days: 3
```

[Run locally on Windows or Linux](https://github.com/Mattbusel/remoteid#prebuilt-cli) · [Source and fixtures](https://github.com/Mattbusel/remoteid/tree/53ab7f3f070f2c6efc57548188143d045c236133)

## Default check

```yaml
steps:
  - uses: actions/checkout@d23441a48e516b6c34aea4fa41551a30e30af803
  - uses: Mattbusel/remoteid-spoof-replay-action@v1.1.0
```

## Default inputs

| Input | Description | Required |
| --- | --- | --- |
| `receiver` | Command that reads one capture ({capture} is replaced by its path) and prints one JSON object per transmitter it shows, for example {"mac": "...", "uas_id": "...", "verdict": "spoofed"}. A line with no verdict counts as accepted. Empty: remoteid itself is the receiver. | no |
| `link` | Captures to replay, wifi, ble or all. | no |
| `args` | More remoteid-replay options, for example "--legit field.pcap --fail-on-missed". | no |
| `version` | remoteid version that provides remoteid-replay, or "local" to use the remoteid-replay already on PATH. | no |

Full documentation: https://github.com/Mattbusel/remoteid

## Hosted service

For multi-receiver fusion, [compare UAS Pro plans from $149/month](https://uas.tensorust.com/?utm_source=github_marketplace&utm_medium=action&utm_campaign=receiver-qa#pricing).

License: MIT.
