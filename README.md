# PDF2PIC

## 特徴
PDFからpng, jpegなどの画像ファイルに出力するCLIアプリケーション

> [!NOTE]
> 現在開発中です。変換機能はまだ実装されていません。

## 必要な環境
- Windows 64bit(現在はほかの OS に対応していません)
- インターネット接続(初回の構成時に PDFium をダウンロードします)
- 次のどちらかのビルド環境

| プリセット | コンパイラ | CMake | その他 |
|---|---|---|---|
| `gcc-x64` | C++23 に対応した GCC(MSYS2 UCRT64 など) | 3.28 以上 | Ninja |
| `msvc-x64` | Visual Studio 2026 の MSVC | 4.2 以上 | なし |

Windows 11 上の GCC 16.2.0 (MSYS2 UCRT64) と Visual Studio 2026 で、ビルドを確認しています。

## ビルド
リポジトリを取得します。

```sh
git clone https://github.com/Jiku0123/PDF2PIC.git
cd PDF2PIC
```

GCC を使う場合:

```sh
cmake --preset gcc-x64
cmake --build --preset gcc-x64-release
```

MSVC を使う場合:

```sh
cmake --preset msvc-x64
cmake --build --preset msvc-x64-release
```

実行ファイルは `out/build/<プリセット名>/Release/pdf2pic.exe` に生成されます。同じフォルダにコピーされる `pdfium.dll` は実行に必要です。

デバッグ用にビルドする場合は、ビルドプリセット名の `release` を `debug` に変えてください。実行ファイルは `Release` の代わりに `Debug` フォルダに生成されます。

## 使用ライブラリ
- [PDFium](https://pdfium.googlesource.com/pdfium/)([pdfium-binaries](https://github.com/bblanchon/pdfium-binaries) のビルド済みファイルを使用)

## ライセンス
[MIT License](LICENSE)
