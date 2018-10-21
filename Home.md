# 「An Incremental Approach to Compiler Construction for RISC-V」のwikiページへようこそ!

## 3.0. 前準備

[README](https://github.com/horie-t/iacc-riscv/blob/master/README.md)の通りの作業をして、Hello, world!プログラムが動いて、Scheme処理系を開始、終了できれば、開発環境の準備は完了。

RISC-Vをターゲット・アーキテクチャにするので、命令セットの知識はある程度は必要。全部の仕様の知識は必要なくて、[ユーザ・レベル仕様書](https://riscv.org/specifications/)の2章の「RV32I 基本整数命令セット」まで読んでおけば、大丈夫だと思う。RISC系のアセンブラを分かる人なら、多分、それで十分なはず。

20章の「RISC-V アセンブラ・プログラマーのためのハンドブック」は何気に役に立つ。

英語が苦手な人にとっては、(推敲が終わってないようですが)[和訳](https://github.com/shibatchii/RISC-V)を読むのも手かも。

Schemeについては、本もたくさんあるし、解説サイトもあるので、好きなものを読むの良いでしょう。ただし、一度は『[計算機プログラムの構造と解釈](https://github.com/hiroshi-manabe/sicp-pdf)』は、読んでおいた方がいいです。30年前から、何が変わって、何が変わらずに残っている課題なのかが、把握できるでしょう。

## 3.1. Integers

test.c ファイルを、以下の内容で作成します。

```c
int scheme_entry()
{
  return 42;
}
```

アセンブラ・ファイルを、以下のように作成します。

```bash
riscv64-unknown-elf-gcc -O3 --omit-frame-pointer -S test.c
```

ファイルの内容は以下の通り

```
	.file	"test.c"
	.option nopic
	.text
	.align	1
	.globl	scheme_entry
	.type	scheme_entry, @function
scheme_entry:
	li	a0,42
	ret
	.size	scheme_entry, .-scheme_entry
	.ident	"GCC: (GNU) 7.2.0"
```

アセンブリ言語に詳しくない人のために説明しておくと、重要なのは以下の部分。

.text :	ここから先はテキスト領域(プログラムの領域)であるとの宣言
.global : .sファイル以外からも、シンボルscheme_entryにアクセスできるように宣言
scheme_entry: : 関数や変数の名前の宣言

実際に実行する命令の部分は以下

```
	li	a0,42
	ret
```

li: load immidiateの略で、即値をレジスタに、代入(load)します。この場合、42をa0レジスタに代入しています。a0レジスタは、関数の戻り値(もしくは関数の最初の引数)用のレジスタになっています。各レジスタの用途は、RISC-Vの仕様書の20章の「RISC-V アセンブラ・プログラマーのためのハンドブック」に、呼び出し規約として定められています。

ret: returnの略。関数の呼び出し元に戻る命令です。戻り先のアドレスはra(return address)レジスタに呼び出し元が設定して、呼び出して来ています。

これで、

```c
  return 42;
```

が実装されています。

このファイルを動かすためにmain関数を定義した以下のファイルを作成します。(test.cのヘッダファイルはどこに言ったととかツッコミがあるのですが、この場合は警告が表示されるが動くので省略)

```c
#include <stdio.h>

int main(int argc, char *argv)
{
  printf("%d\n", scheme_entry());
  return 0;
}
```

以下のようにコンパイル、アセンブルして、実行すると「42」が表示されます。「.s」のアセンブラ・ファイルを指定している点に注意。

```bash
riscv64-unknown-elf-gcc test.s runtime.c -o scheme_entry
spike pk scheme_entry
```

本論文ではコンパイラとして、Schemeのプログラムを、test.sのようなアセンブリ言語に変換する部分を作ろうとしています。tutorialの方を見ると以下のようなコードになっています。

```scheme
(load "test-driver.scm")
(load "tests-1.1-req.scm")

(define (emit-program x)
  (unless (integer? x) (error ---))
  (emit " .text")
  (emit " .globl scheme_entry")
  (emit " .type scheme_entry, @function")
  (emit "scheme_entry:")
  (emit " movl $~s, %eax" x)
  (emit " ret"))
```

loadの後の、scmファイルについてはひとまず後回しにして、emitなんて関数は、Schemeにはありません。やりたいことは、書式付の引数表示をしたいようです。表示をした後に、改行もしておく必要がありそうです。

Schemeの標準には、書式付の表示の関数はありませんが、SRFI(Scheme Request for Implementation)として、SRFI 28に書式付文字列の生成関数の仕様が定義されており、Kawaには標準定義されているので、emitを以下のように定義します。

```scheme
(define (emit . args)
  (apply format #t args)
  (newline))
```

これを使って、emit-program のRISC-V版を作成します。

```scheme
(define (emit-program x)
  (unless (integer? x) (error "not integer"))
  (emit "	.text")
  (emit "	.globl scheme_entry")
  (emit "	.type scheme_entry, @function")
  (emit "scheme_entry:")
  (emit "	li a0, $~s" x)
  (emit "	ret"))
```

これらをまとめて、42を引数にしてemit-programを実行する、以下のtest.scmのSchemeスクリプト・ファイルを作成します。

```scheme
(define (emit . args)
  (apply format #t args)
  (newline))

(define (emit-program x)
  (unless (integer? x) (error "not integer"))
  (emit "	.text")
  (emit "	.globl scheme_entry")
  (emit "	.type scheme_entry, @function")
  (emit "scheme_entry:")
  (emit "	li a0, ~s" x)
  (emit "	ret"))

(emit-program 42)
```

Kawaを以下のように実行して、アセンブリ言語のファイルを生成します。

```bash
kawa --script test.scm >test_scheme.s
```

生成したアセンブリ言語ファイルを使って実行ファイルを作成し、実行すると「42」が表示されまます。

```bash
riscv64-unknown-elf-gcc test_scheme.s runtime.c -o scheme_entry_scheme_ver
spike pk scheme_entry_scheme_ver
```

## 3.2. 即値定数(Immediate Constants)

2ステップ目以降は別ページに記載します。

第2ステップ: [[即値定数|immediate-constants]]について

## 3.3. 単項基本演算(Unary Primitives)

第3ステップ: [[単項基本演算|unary-primitives]]について

## 3.6. 条件式(Conditional Expressions)

チュートリアルの方は、こちらが先になっているので、論文とは順番を入れ替えています。

第6ステップ: [[条件式|conditional-expressions]]について

## 3.4. 二項基本演算(Binary Primitives)

第4ステップ: [[二項基本演算|binary-primitives]]について

## 3.5. ローカル変数(Local Variables)

第5ステップ: [[ローカル変数|local-variables]]について

## 3.8. 手続き呼び出し(Procedure Calls)

チュートリアルの方は、こちらが先になっているので、論文とは順番を入れ替えています。

第8ステップ: [[手続き呼び出し|procedure-calls]]について

## 3.10 末尾呼び出しの最適化(Proper Tail Calls)

ここも、論文とは順番を入れ替えています。

第10ステップ: [[末尾呼び出しの最適化|proper tail calls]]について

## 3.7 ヒープ割り当て(Heap Allocation)

前に、戻っています。メモリの割り当ての話だけかと思ったら、かなり盛り沢山の内容です。

第7ステップ: [[ヒープ割り当て|heap-allocation]]について

## 3.8 クロージャ(Closures)

ここから、チュートリアルはなくなります。 orz

しかも、かなり難しい。

第8ステップ: [[クロージャ|closures]]について

## 3.12, 3.13 代入(Assignment)、文法の拡張(Extending the Syntax)

代入を処理するために、α変換とかが必要になるので、12、13ステップは同時にやってしまいます。

第12, 13ステップ: [[代入、文法の拡張|assignment-and-extending-the-syntax]]について

## 3.11 複合定数(Complex Constants)

第11ステップ: [[複合定数|complex-constants]]について

## 3.17 可変長引数の手続き(Variable-arity Procedures)

第17ステップ: [[可変長引数の手続き|variable-arity-procedures]]について

## 3.14 シンボル、ライブラリ、分割コンパイル(Symbols, Libraries, and Separate Compilation)

第14ステップ: [[シンボル、ライブラリ、分割コンパイル|symbols-libraries-and-separate-compilation]]について