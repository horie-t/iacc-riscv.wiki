# ヒープ割り当て(Heap Allocation)

今まで、このコンパイラで扱えた、値の種類は、30ビットの数値、文字、真偽、空のリストと言った、32ビットの数値で表現できるものだけでした。

ここからは、32ビットを超えるデータ、Schemeのペア、ベクトル、文字列等を扱えるようにします。二項基本演算の時に、スタック領域と呼ばれるメモリ領域を使いました。今回は、ヒープ領域と呼ばれるメモリ領域を使用します。

## ヒープ領域

スタック領域は、大きなアドレスから始まって、そこに小さいアドレスに向かって、どんどん値を積み重ねる形で、メモリ領域を使用していきました。(領域を使い終わったら、スタック・ポインタを移動させて、順番に領域を解放していました) ヒープ領域は、スタック領域とは異なり、小さなアドレスから大きなアドレスに向かって、領域を使っていきます。(本ステップでは使った後の後片付けは扱いません)

```
 TODO: スタック領域 ヒープ領域の図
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

では、一番簡単な例として、Schemeのペアをヒープ領域に確保してみます。ペアは、その名の通り、2つの値を一組にしたものです。今まで1つの値は32ビット(4バイト)の値だったので、それが2つで8バイトの領域をヒープ領域に確保すればよい事になります。8バイトの領域の前半4バイトにペアの最初の値、後半に後の値を保存すればよい事になります。

```
TODO:

  ペアをヒープ領域に確保した図

  確保したペアに対するタグ付きポインタ

```

ペアのタグは、2進数で001とする事にします。このようにすると、ペアの作成のconsは以下のようになります。ヒープ領域の空き領域のアドレスはs0ポインタに別途設定されているものとしています。

```scheme
(define-primitive (cons si env arg1 arg2)
  (emit-binop si env arg1 arg2)
  (emit-stack-save (next-stack-index si))
  (emit-heap-alloc pairsize)
  (emit "	ori a0, a0, ~s" pairtag)
  (emit-stack-to-heap si (- paircar pairtag))
  (emit-stack-to-heap (next-stack-index si) (- paircdr pairtag)))

(define pairtag #b001)			; ペアのタグ
(define paircar 0)			; ペア中のcar部分のオフセット
(define paircdr 4)			; ペア中のcdr部分のオフセット

(define objshift 2)

;;; ヒープメモリ確保時の最低サイズ(バイト)
(define heap-cell-size (ash 1 objshift))

;;; ヒープメモリを確保します。確保したアドレスはa0に設定
;; size 確保するバイト数
(define (emit-heap-alloc size)
  (let ((alloc-size (* (+ (div (- size 1) heap-cell-size) 1) heap-cell-size)))
    (emit "	mv s0, a0")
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
  (emit "  and $~s, %al" objmask)
  (emit "  cmp $~s, %al" pairtag)
  (emit-cmp-bool))

(define-primitive (car si env arg)
  (emit-expr si env arg)
  (emit-heap-load (- paircar pairtag)))

(define-primitive (cdr si env arg)
  (emit-expr si env arg)
  (emit-heap-load (- paircdr pairtag)))
```

### ヒープ領域の確保

Scheme側で、ヒープ領域を使う準備はできましたが、肝心のヒープ領域が用意されていません。ヒープ領域は、C言語側で用意してScheme側に渡すようにします。

まず、runtime.c を修正して、ヒープ領域を確保して、Schemeを呼び出す時にヒープ領域のポインタを渡すようにします。

```c
int scheme_entry(void *heap);

int main(int argc, char *argv)
{
  void *heap = malloc(16 * 1024); /* ヒープ領域(16KB) */
  
  print_ptr(scheme_entry(heap));

  free(heap)
  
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