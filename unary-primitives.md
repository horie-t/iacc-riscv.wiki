# 単項基本演算(Unary Primitives)

論文の方だけだと難しすぎる… Tutorialの方を見ながらやっと理解できる程度。

## 単項演算

定数が扱えるようになったので、次に引数を一つだけとる演算を実装します。例えばfxadd1(引数に1を加える演算)、fxsub1(引数から1を引く演算)です。

Schemeでは、このような演算を以下のように書きます。eがfxadd1の引数になります。

```scheme
(fxadd1 e)
```

## プログラムの分割

処理が複雑になってくるので、それに合わせて、プログラムも一枚岩のものではなく、分割された構成のものを組み合わせるようにします。

まずは、emit-programを、プログラム全体としての定形出力の部分と、プログラムの内容に応じた処理(emit-expr)に分離します。まずは、emit-programを以下のように書き換えます。

```scheme
(define (emit-program expr)
  (emit "	.text")
  (emit "	.globl scheme_entry")
  (emit "	.type scheme_entry, @function")
  (emit "scheme_entry:")
  (emit-expr expr)
  (emit "	ret"))
```

emit-exprは、以下のようになります。単純に手続き化しただけですね。

```scheme
(define (emit-expr expr)
  (unless (immediate? expr) (error "not integer"))
  (emit "	li a0, ~s" (immediate-rep expr)))
```

## 単項演算の処理部の実装

ここからは、emit-exprを即値の場合と、単項演算の場合に対応させるように修正していきます。まずは、即値に対応したバージョンを作ります。

```scheme
(define (emit-immediate expr)
  (emit "	li a0, ~s" (immediate-rep x)))

(define (emit-expr expr)
  (cond
   ((immediate? expr) (emit-immediate expr))
   ((primcall? expr) (emit-primcall expr))
   (else (error "imvalid expr"))))
```

## 基本手続きかどうかの判定

次に、抜けている手続きの primcall? と、 emit-primcall を作成していきます。まずは、 primecall? について

```scheme
;;; 単項演算呼び出し(単項演算処理)かどうかを返します。
; 単項演算呼び出しは(op arg)の形式なので、最初はpairで、carがprimitive?がtrueを返すものでなければならない。
(define (primcall? expr)
  (and (pair? expr) (primitive? (car expr))))
```

primitive? については、*prop* と言うグローバルのハッシュテーブルを利用します。 *prop* は、ハッシュテーブルをvalueに持つ、ハッシュテーブルです。第一段階のkeyは、 primitive のシンボル fxadd1 等で、そのvalueのハッシュテーブルは、 primitiveであるかどうか、引数の数、emmit処理の内容の3つです。この *prop* から値を取得するために、以下の手続きを定義します。

```scheme
(import (rnrs hashtables))

(define *prop* (make-eq-hashtable))

(define (getprop x property)
  (hashtable-ref
   (hashtable-ref *prop* x #f)
   property #f))
```

ちなみに *prop* に値をセットするには、以下のようにします。

```scheme
(define (putprop x property val)
  (let ((entry (hashtable-ref *prop* x #f)))
    (if entry
	(hashtable-set! entry property val)
	(hashtable-set! *prop* 
			x
			(let ((entry (make-eq-hashtable)))
			  (hashtable-set! entry property val)
			  entry)))))
```

このようなハッシュテーブルがあるなら、 primitive? は以下のように定義できます。

```scheme
;;; 引数が基本演算かどうかを返します。
(define (primitive? x)
  (and (symbol? x) (getprop x '*is-prime*)))
```

fxadd1 のような基本演算には、primitiveであるかどうか、引数の数、emmit処理の内容の3つの情報の定義が毎回、必要なので、以下のマクロを定義します。

```scheme
(define-syntax define-primitive
  (syntax-rules ()
    ((_ (prime-name arg* ...) body body* ...)
     (begin
       (putprop 'prime-name '*is-prime* #)
       (putprop 'prime-name '*arg-count
		(length '(arg* ...)))
       (putprop 'prime-name '*emmiter*
		(lambda (arg* ...)
		  body body* ...))))))
```

このマクロを使うと、 fxadd1 は以下のように定義できます。

```scheme
(define-primitive (fxadd1 arg)
  (emit-expr arg)
  (emit "	addi a0, a0, ~s" (immediate-rep 1)))
```

## 基本手続きのemit

最初の方に戻って、 emit-primcall は以下のように定義できます。

```scheme
(define (emit-primcall expr)
  (let ((prim (car expr))
	(args (cdr expr)))
    (apply (primitive-emitter prim) args)))

(define (primitive-emitter x)
  (or (getprop x '*emmiter*) (error "primitive-emitter: not exist emmiter")))
```

以下のように変更すれば、(fxadd1 3)のコンパイルができます。

```scheme
(emit-program '(fxadd1 3))
```

あとは、その他の単項演算を実装していくだけです。