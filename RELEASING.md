# Build and release

Each package builds for Windows x64 and Apple Silicon. The macOS packages
require macOS 26 or later.

| Option | What it builds |
| --- | --- |
| `all` | Both packages |
| `iiq_utils` | `iiqprofile` and `iiqutils` in one ZIP per platform |
| `iiqremap` | The IIQRemap Qt 6 application |

## Build without releasing

1. In GitHub, open **Actions**, select **Component builds**, and click **Run workflow**.
2. Choose a branch and a component, or select `all`, then click **Run workflow**.
3. Download the ZIPs and their SHA-256 checksum files from the run's **Artifacts** section.

Manual builds use the application version for IIQRemap and `snapshot-<commit>`
for `iiq_utils`.

## Publish a release

1. Push the commit you want to release, including the workflow files. Create
   and push a tag with two or three numeric version parts. For both packages,
   use a `release-v<version>` tag.

   ```sh
   git tag release-v1.2.0
   git push origin release-v1.2.0
   ```

2. In GitHub, create a release for that tag and click **Publish release**. The
   release must allow assets to be added after publication.
3. The **Release components** workflow builds the tagged commit. When all
   builds pass, it attaches one ZIP per package and platform to the release's
   **Assets** section, plus a single `SHA256SUMS` file. A combined release
   contains four ZIPs.

`iiq_utils` uses the version from the tag, for example
`iiq_utils-1.2.0-windows-x64.zip`. IIQRemap uses the version from
[`IIQRemap/VERSION.txt`](IIQRemap/VERSION.txt), for example
`iiqremap-1.2.0-macos-arm64.zip`.

To release one package, use `iiq_utils-v<version>` or `iiqremap-v<version>`.
An IIQRemap-only tag must match `IIQRemap/VERSION.txt` in the tagged commit.
