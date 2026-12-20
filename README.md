# lmgui (formerly guiauto)

Drive graphical apps from a script or an AI agent: see what is on the screen and
click and type into it. For terminal programs, see
[lmtui](https://github.com/lmctl-ai/lmtui) (formerly tuiauto).

- **Proprietary, free preview; see [LICENSE](LICENSE).** Closed source: this
  repository holds the documentation and the release builds only.
- **Releases:** <https://github.com/lmctl-ai/lmgui/releases> (the latest:
  <https://github.com/lmctl-ai/lmgui/releases/latest>).

guiauto is now called lmgui. The old names keep working: this repository was
`lmctl-ai/guiauto-dist` and GitHub redirects every old link, release downloads
included; each release has every archive under both names (`lmgui-*` and
`guiauto-*`); and the program is still `guiauto` for now.

## Install

On Windows, with [lmctl](https://lmctl.ai) or
[lminstall](https://github.com/lmctl-ai/lminstall):

```console
> lmctl install guiauto
> lminstall install guiauto
```

Or download the archive for your platform from the
[latest release](https://github.com/lmctl-ai/lmgui/releases/latest), check it
against `SHA256SUMS`, and put the program on your `PATH`.

| Platform | Archive | Old name (same bytes) |
|---|---|---|
| Windows x64 | `lmgui-windows-x64.zip` (contains `guiauto.exe`) | `guiauto-windows-x64.zip` |
| Linux x64 | `lmgui-linux-x64.tar.gz` | `guiauto-linux-x64.tar.gz` |

Each release also has the archives under versioned names, such as
`lmgui-v0.1.14-windows-x64.zip` and `guiauto-v0.1.14-windows-x64.zip`.

```console
$ curl -LO https://github.com/lmctl-ai/lmgui/releases/latest/download/lmgui-windows-x64.zip
$ curl -LO https://github.com/lmctl-ai/lmgui/releases/latest/download/SHA256SUMS
$ sha256sum --ignore-missing -c SHA256SUMS
```

`lmctl terminal` installs it this way when it is missing.

## License

Proprietary, free preview; see [LICENSE](LICENSE).
