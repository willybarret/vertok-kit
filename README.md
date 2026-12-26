# Vertok kit

The SDK and the compiler that build the firmware of Vertok, kept together so
that it can always be built, even if the originals disappear. Nothing here is
mine, and nothing is changed: these are the files as JieLi published them.

| | What it is | Where it comes from | License |
|---|---|---|---|
| `sdk/` | JieLi's SDK for the AC695X chip (BR23), only the parts that the build uses: `apps/common`, `apps/hid`, `cpu/br23` and `include_lib` | [Jieli-Tech/fw-AC63_BT_SDK](https://github.com/Jieli-Tech/fw-AC63_BT_SDK), at the commit in `SDK_COMMIT` | Apache-2.0, in `sdk/LICENSE` |
| `compiler/` | JieLi's toolchain for Linux, 20260730.1 (clang 4.0.1), whole | <https://pkgman.jieliapp.com/s/linux-toolchain>, the archive with sha256 `a1545cddbc451a06bac43eb5cd96d831470c42a97c5c0b1f98879a20fc7647bd` | JieLi gives none with it |

The files belong to their authors. If you are one of them and don't want them
here, open an issue.
