# ヒープ割り当て(Heap Allocation)

今まで、このコンパイラで扱えた、値の種類は、30ビットの数値、文字、真偽、空のリストと言った、32ビットの数値で表現できるものだけでした。

ここからは、32ビットを超えるデータ、Schemeのペア、ベクトル、文字列等を扱えるようにします。二項基本演算の時に、スタック領域と呼ばれるメモリ領域を使いました。今回は、ヒープ領域と呼ばれるメモリ領域を使用します。

## ヒープ領域

スタック領域は、大きなアドレスから始まって、そこに小さいアドレスに向かって、どんどん値を積み重ねる形で、メモリ領域を使用していきました。(領域を使い終わったら、スタック・ポインタを移動させて、順番に領域を解放していました) ヒープ領域は、スタック領域とは異なり、小さなアドレスから大きなアドレスに向かって、領域を使っていきます。(本ステップでは使った後の後片付けは扱いません)
	 
```									  
         +-----------+               +----------+  
         |           |     ヒープ開始 |  データ    |
         |           |               +----------+  
         | 空き領域   |               |  データ   |
         |           |               +----------+  
         |           |               |          |  
         +-----------+               |          |  
         | ローカル変数|               |          |
         +-----------+               |  空き領域  |
         |    引数    |               |          | 
         +-----------+               |          |  
         |    引数    |               |          | 
         +-----------+               +----------+  
       	 										   
           スタック領域                   ヒープ領域
```												   
												   
												   
												   
## タグ付きポインタ再び							   
												   
スタック領域に保存したデータは、タグ付きポインタでアクセスします。ヒープ領域のデータにアクセスするためのタグ付きポインタは、以下の形式になっています。
												   
```												   
 31                  3  2 0						   
+---------------------+-----+					   
| ヒープ領域のアドレス   | XXX |				   
+---------------------+-----+					   
												   
```												   
												   
ここで、XXXの3ビットは、データの型を表すタグ情報になっています。ただし、X00は整数、111は、文字データやその他に使われてしまっているので、残り5種類でやりくりします。ヒープ領域のアドレスのビット・フィールドが、実データがあるアドレスを指し示(ポイント)しています。ただし、0〜2の3ビット分を型情報に使っているので、アドレスは8バイトおきのアドレスしか表現できません。ですので、ヒープ領域にメモリを確保する時は、8の倍数単位でメモリを確保しないといけなくなっています。
												   
### ペアの実装									   
												   
では、一番簡単な例として、Schemeのペアをヒープ領域に確保してみます。ペアは、その名の通り、2つの値を一組にしたものです。今まで1つの値は32ビット(4バイト)の値だったので、それが2つで8バイトの領域をヒープ領域に確保すればよい事になります。8バイトの領域の前半4バイトにペアの最初の値、後半に後の値を保存すればよい事になります。ここで、ペアのタグは、2進数で001とする事にします。
												   
```
(cons 1 2) の場合

          +----------+
          |  　1     |  <----+ 確保したメモリの最初のアドレスを指す
          +----------+       |
          |    2     |       |
          +----------+       |
          |          |       |
          |          |       |
          |          |       |
          |  空き領域  |       |
          |          |       |
          |          |       |
          |          |       |
          +----------+       |
                             |
                             |
           +-----------------+
           |
           |
 31        |         3  2 0
+---------------------+-----+
| ヒープ領域のアドレス   | 001 |
+---------------------+-----+

ペアオブジェクト(a0レジスタやスタック上での値)

```

このようにすると、ペアの作成のconsは以下のようになります。ヒープ領域の空き領域のアドレスはs0ポインタに別途設定されているものとしています。

```scheme
(define-primitive (cons si env arg1 arg2)
  (emit-binop si env arg1 arg2)
  (emit-stack-save (next-stack-index si))
  (emit-heap-alloc pairsize)
  (emit "	ori a0, a0, ~s" pairtag)
  (emit-stack-to-heap si (- paircar pairtag))
  (emit-stack-to-heap (next-stack-index si) (- paircdr pairtag)))

(define pairtag #b001)			; ペアのタグ
(define pairsize 8)			; ペアのメモリサイズ(バイト)
(define paircar 0)			; ペア中のcar部分のオフセット
(define paircdr 4)			; ペア中のcdr部分のオフセット

(define objshift 2)

;;; ヒープメモリ確保時の最低サイズ(バイト)
(define heap-cell-size (ash 1 objshift))

;;; ヒープメモリを確保します。確保したアドレスはa0に設定
;; size 確保するバイト数
(define (emit-heap-alloc size)
  (let ((alloc-size (* (+ (div (- size 1) heap-cell-size) 1) heap-cell-size)))
    (emit "	mv a0, s0")
    (emit "	addi s0, s0, ~s" (* alloc-size bytes))))

;;; スタックの値をヒープにコピーします。
;; si コピー元の値のスタックインデックス
;; offset a0+offset のアドレスに値をコピーします。
(define (emit-stack-to-heap si offset)
  (emit "	lw t0, ~s(sp)" si)
  (emit "	sw t0, ~s(s0)" offset))

;;; ヒープの値をa0に読み込みます。
;; offset a0+offset のアドレスの値を読み込みます
(define (emit-heap-load offset)
  (emit "	lw a0, ~s(a0)" offset))
```

pair?、car、cdrは以下のようになります。

```scheme
(define-primitive (pair? si env arg)
  (emit-expr si env arg)
  (emit "	andi a0, a0, ~s" objmask)
  (emit "	li t0, ~s" pairtag)
  (emit "	sub a0, a0, t0")
  (emit "	seqz a0, a0")
  (emit "	slli a0, a0, ~s" bool_bit)
  (emit "	ori  a0, a0, ~s" bool_f))

(define-primitive (car si env arg)
  (emit-expr si env arg)
  (emit-heap-load (- paircar pairtag)))

(define-primitive (cdr si env arg)
  (emit-expr si env arg)
  (emit-heap-load (- paircdr pairtag)))
```

### ヒープ領域の確保

Scheme側で、ヒープ領域を使う準備はできましたが、肝心のヒープ領域が用意されていません。ヒープ領域は、リンカスクリプトで用意してScheme側に渡すようにします。

以下の実行例のように、gccを `-Wl,--verbose` オプションを付けて実行して、デフォルトのリンカスクリプトを出力します。リンカスクリプトは、`=======` で囲まれた部分です。

```
$ riscv64-unknown-elf-gcc -Wl,--verbose
GNU ld (GNU Binutils) 2.29
  サポートされているエミュレーション:
   elf64lriscv
   elf32lriscv
内部リンカスクリプトを使用しています:
==================================================
/* Script for -z combreloc: combine and sort reloc sections */
/* Copyright (C) 2014-2017 Free Software Foundation, Inc.
   Copying and distribution of this script, with or without modification,
   are permitted in any medium without royalty provided the copyright
   notice and this notice are preserved.  */
OUTPUT_FORMAT("elf64-littleriscv", "elf64-littleriscv",
	      "elf64-littleriscv")
OUTPUT_ARCH(riscv)
ENTRY(_start)
SEARCH_DIR("/usr/local/share/riscv/riscv64-unknown-elf/lib");
SECTIONS
{
  /* Read-only sections, merged into text segment: */
  PROVIDE (__executable_start = SEGMENT_START("text-segment", 0x10000)); . = SEGMENT_START("text-segment", 0x10000) + SIZEOF_HEADERS;
  .interp         : { *(.interp) }

(中略)

  /DISCARD/ : { *(.note.GNU-stack) *(.gnu_debuglink) *(.gnu.lto_*) }
}


==================================================
/usr/local/share/riscv/lib/gcc/riscv64-unknown-elf/7.2.0/../../../../riscv64-unknown-elf/lib/crt0.o を開くのに成功しました

(後略)
```

このデフォルトのリンカスクリプトの最後に、以下の部分を追加した link.ld ファイルを作成します。これで16KB(0x4000バイト)のヒープ領域が確保されます。

```
  /DISCARD/ : { *(.note.GNU-stack) *(.gnu_debuglink) *(.gnu.lto_*) }

  . = ALIGN(8);

  .heap : {
  	PROVIDE(heap = .);
  	. = . + 0x4000;
  } 
}
```

このようにリンカスクリプトを設定すると、heapと言う名前で、C言語側からアクセスできます。
次に、runtime.c を修正して、Schemeを呼び出す時にヒープ領域のポインタを渡すようにします。

```c
int scheme_entry(void *heap);

int main(int argc, char *argv)
{
  extern void *heap;
  
  print_ptr(scheme_entry(heap));
    
  return 0;
}
```

次に、Scheme側の scheme_entry を修正します。まず、s0レジスタを、heapの空き領域アドレスの保持に使う事にしたので、元のs0レジスタの値をスタックに退避、復元するようにします。そして、scheme_entry の最初の引数heapの値は、呼び出し規約によりa0レジスタに設定されているので、a0をs0にコピーします。

```scheme
(define (emit-program program)
  (emit-function-header "scheme_entry")
  (emit "	addi sp, sp, ~s" (- (* wordsize 2))
  (emit "	sw ra, 0(sp)")
  (emit "	sw s0, ~s(sp)" wordsize) ; 呼び出し元(C言語側)で使っていたs0をスタックに退避
  (emit "	mv s0, a0")		; heapの空きアドレスは、s0レジスタに保存する。
  (emit "	call L_scheme_entry")
  (emit "	lw ra, 0(sp)")
  (emit "	lw s0, ~s(sp)" wordsize) ; 呼び出し元(C言語側)で使っていたs0をスタックから復元
  (emit "	addi sp, sp, ~s" (* wordsize 2)
  (emit "	ret")
  (cond
   ((letrec? program) (emit-letrec program))
   (else
    (emit-scheme-entry program ()))))
```

## begin 形式の実装

ペアや、ベクトルに対する操作に、set-car!、set-cdr!、vector-set! 等があります。このような操作を行った後は操作を行ったペアやベクトルを返すようにしたい場合がほとんどです。

```scheme
(vector-set! some-vec 0 1)
(vector-set! some-vec 1 3)
(vector-set! some-vec 2 5)
(vector-set! some-vec 3 7)
some-vec   ; some-vecを戻り値にしたい
```

このように、一連の操作をして最後に値を返すには　begin 形式を使います。

```scheme
(begin (vector-set! some-vec 0 1)
       (vector-set! some-vec 1 3)
       (vector-set! some-vec 2 5)
       (vector-set! some-vec 3 7)
       some-vec)   ; some-vecを戻り値にしたい
```

let 形式でも、以下のように書けると便利です。

```scheme
(let ((vec (make-vector 4)))
   (vector-set! vec 0 1)
   (vector-set! vec 1 3)
   (vector-set! vec 2 5)
   (vector-set! vec 3 7)
   vec)
```

これは実質的には以下の形式と同じですので、コンパイル時に以下の形式に書き換えてしまいます。

```scheme
(let ((vec (make-vector 4)))
   (begin (vector-set! vec 0 1)
          (vector-set! vec 1 3)
          (vector-set! vec 2 5)
          (vector-set! vec 3 7)
          vec))
```

では、begin を実装していきます。

まず、最初にbegin 等の式の書式の判定の共通手続き `tagged-form` を作成しています。これに合わせて、let?やand?の判定もリファクタリングします。

```scheme
;;; 式の書式判定ユーティリティ
;; (tag ....) の形式かどうかを判定します。
(define (tagged-form? tag expr)
  (and (list? expr) (not (null? expr)) (eq? (car expr) tag)))

;;; begin形式かどうかを返します。
(define (begin? expr)
  (tagged-form? 'begin expr))

(define (emit-begin si env tail expr)
  (emit-seq si env tail (cdr expr)))

;; 連続した式を出力します
;; seq 連続した式。例: ((set-car! some-pair 7) (set-cdr! come-pair 5) some-pair) 
(define (emit-seq si env tail seq)
  (cond
   ((null? seq) (error "empty seq"))
   ((null? (cdr seq))                  ; 連続式の末尾の場合
    (emit-any-expr si env tail (car seq)))
   (else                               ; 連続式の途中の場合
    (emit-expr si env (car seq))
    (emit-seq si env tail (cdr seq)))))
```

let-body を返す段階で、以下のように begin 形式に変換します。

```scheme
(define (let-body expr)
  (if (null? (cdddr expr))
      (caddr expr)
      (make-begin (cddr expr))))
```

後は、 `emit-any-expr` に処理を追加するだけです。

```scheme
(define (emit-any-expr si env tail expr)
  (cond
   ((immediate? expr) (emit-immediate expr) (emit-ret-if tail)) ; 即値の場合は、si、envを必要としない。
   ((variable? expr)  (emit-variable-ref env expr) (emit-ret-if tail))
   ((if? expr)        (emit-if si env tail expr))
   ((and? expr)       (emit-and si env expr) (emit-ret-if tail))
   ((or? expr)        (emit-or si env expr) (emit-ret-if tail))
   ((let? expr)       (emit-let si env tail expr))
   ((let*? expr)      (emit-let* si env tail expr))
   ((begin? expr)    (emit-begin si env tail expr))
   ((primcall? expr)  (emit-primcall si env expr) (emit-ret-if tail))
   ((app? expr env)   (emit-app si env tail expr))
   (else (error "imvalid expr: " expr))))
```

## set-car!、 set-cdr!の実装

以下のように実装するだけです。

```scheme
;;; set-car!
(define-primitive (set-car! si env arg1 arg2)
  (emit-binop si env arg2 arg1)
  (emit-stack-to-heap si (- paircar pairtag)))

;;; set-cdr!
(define-primitive (set-cdr! si env arg1 arg2)
  (emit-binop si env arg2 arg1)
  (emit-stack-to-heap si (- paircdr pairtag)))
```

## その他のオブジェクト

ペアの他の、ベクトルや文字列も同様に実装します。 オブジェクト同士を比較するeq?も実装しておきます。

