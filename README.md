# frontrun-bot

Frontrun Bot is an open-source project for frontrun bot. It provides CLI tooling, API integration
and offline-safe execution. The executable runs locally, reads options from configuration files and
returns structured output for scripts and terminal review.

## Download

| Platform | Archive | Link |
| --- | --- | --- |
| Windows | zip | [Download](../../releases/latest/download/frontrun-bot-win-x64.zip) |
| macOS | zip | [Download](../../releases/latest/download/frontrun-bot-macos-universal.zip) |
| Linux | tar.gz | [Download](../../releases/latest/download/frontrun-bot-linux-x86_64.tar.gz) |

Prebuilt archives are available for Windows, macOS and Linux. Unpack the matching file and run `frontrun-bot --help`
to verify the executable.

## What's New

<img src="screenshots/frontrun-bot-windows-5d7b88.png" width="560" alt="frontrun-bot Windows">

<img src="screenshots/frontrun-bot-linux-86cb72.png" width="710" alt="frontrun-bot Linux">

<img src="screenshots/frontrun-bot-macos-9695db.webp" width="620" alt="frontrun-bot macOS">

Version v1.0.0 packages the current CLI workflow with local configuration, structured output and
offline-safe execution.

- Standalone `frontrun-bot` executable for the selected platform.
- Local configuration and command-line workflow with structured output.
- Release notes for v1.0.0 and archive digests included with the repository.

## Output

![frontrun-bot verification output](screenshots/frontrun-bot-view1-6e85da.webp)

Commands print a compact summary of the completed run and write results to the configured output
path. Review the summary and exit status before feeding generated files into other scripts.

## Changelog

Release notes for v1.0.0 and later builds live in [CHANGELOG.md](CHANGELOG.md). Checksums for
published archives are listed in [CHECKSUMS.md](CHECKSUMS.md).

## License

Released under the [MIT](LICENSE) license.
