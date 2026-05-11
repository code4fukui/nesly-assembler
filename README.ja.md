# nesly-assembler

[
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
](https://opensource.org/licenses/MIT)

Nintendo Entertainment System (NES) 用 ROM を作成するための、JavaScript で書かれた 6502 アセンブラです。Deno ランタイム上で動作し、アセンブリソースを実行可能な `.nes` ファイルにコンパイルするためのシンプルなコマンドラインインターフェースを提供します。

このプロジェクトは、[gutomaia](https://github.com/gutomaia/) 氏による [nodeNES](https://github.com/gutomaia/nodeNES) のスリム化されたバージョンです。

## 機能

-   **6502 アセンブリ:** すべての公式オペコードとアドレッシングモードを含む、標準的な 6502 アセンブリ言語をコンパイルします。
-   **iNES ROM フォーマット:** 適切な iNES ヘッダーを持つ `.nes` ファイルを生成し、エミュレーターですぐに読み込める状態にします。
-   **アセンブラディレクティブ:** ROM レイアウト（`.inesprg`, `.ineschr`）、メモリ構成（`.bank`, `.org`）、データの組み込み（`.db`, `.incbin`）を定義するための必須ディレクティブをサポートします。
-   **コマンドラインインターフェース:** ソースファイルをアセンブルするためのシンプルな CLI を提供します。
-   **Deno ベース:** モダンな JavaScript（ES モジュール）で記述されており、Deno ランタイム上で動作します。

## 必要条件

-   [Deno](https://deno.land/) (v1.x 以降)

## はじめに

1.  **リポジトリのクローン:**
    ```bash
    git clone https://github.com/emkay/nesly-assembler.git
    cd nesly-assembler
    ```

2.  **サンプル ROM のアセンブル:**
    リポジトリにはサンプルプロジェクトが含まれています。以下のコマンドを使用して `kawakudari.asm` をコンパイルできます:

    ```bash
    deno run --allow-read --allow-write cli.js example/kawakudari.asm kawakudari.nes
    ```
    これにより、ルートディレクトリに `kawakudari.nes` が作成され、標準的な NES エミュレーターで実行できるようになります。

## CLI の使用方法

アセンブラはコマンドラインから実行し、入力ソースファイルと、オプションで出力ファイルのパスを指定します。

### 構文
```bash
deno run --allow-read --allow-write cli.js <inputFile> [outputFile]
```

### 引数
-   `inputFile`: 6502 アセンブリソースファイルのパス（例: `example/movingsprite.asm`）。
-   `outputFile` (オプション): 出力される `.nes` ファイルの名前。デフォルトは `out.nes` です。

### オプション
-   `-i, --input-file [value]`: 入力ファイルを指定する別の方法です。
-   `-o, --output-file`: 出力ファイルを指定する別の方法です。

## サポートされているディレクティブ

アセンブラは、ROM レイアウトの制御やデータの定義を行うためのいくつかのディレクティブをサポートしています。

| ディレクティブ | 説明 |
| :--- | :--- |
| `.inesprg <n>` | 16KB の PRG-ROM バンク数を設定します。 |
| `.ineschr <n>` | 8KB の CHR-ROM バンク数を設定します。 |
| `.inesmap <n>` | iNES マッパー番号を設定します。 |
| `.inesmir <n>` | ミラーリングタイプを設定します（0=水平, 1=垂直）。 |
| `.bank <n>` | コードやデータを出力するメモリバンクを切り替えます。 |
| `.org <addr>` | プログラムカウンタを特定のアドレスに設定します（例: `$C000`）。 |
| `.db <byte1>, ...` | バイト列を定義します。`.byte` はエイリアスです。 |
| `.dw <word1>, ...` | 16ビットワード列（リトルエンディアン）を定義します。`.word` はエイリアスです。 |
| `.incbin "<file>"` | 生のバイナリファイルを直接 ROM に組み込みます。 |
