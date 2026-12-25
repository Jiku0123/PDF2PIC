# PDF2PIC

## 特徴
PDFからpng, jpegなどの画像ファイルに出力するCLIアプリケーション

> [!NOTE]
> 現在開発中です。変換機能はまだ実装されていません。

## 必要な環境
- CMake 3.24 以上
- C++23 に対応したコンパイラ

Windows 11 + MSYS2 (UCRT64) の GCC 16.2.0 と Ninja でビルドを確認しています。

## ビルド
```sh
git clone https://github.com/Jiku0123/PDF2PIC.git
cd PDF2PIC
cmake -S . -B build
cmake --build build
```

ビルドに成功すると、`build` フォルダに実行ファイル `pdf2pic`(Windows では `pdf2pic.exe`)が生成されます。Visual Studio など一部の環境では、`build/Debug` などのサブフォルダに生成されます。

## ライセンス
[MIT License](LICENSE)
