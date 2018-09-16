# 二項基本演算(Binary Primitives)

今までは、引数が一つの演算しかできませんでした。「+」や「*」のようなに2つの数値を使う演算はできませんでした。(Scheme等のLisp系言語の場合、(+ 1 3 5 7)のように+等は2つより多い引数を取る事もできるのですが、ここでは2つ限定にしています)

```scheme
(+ expr0 expr1)
```

の計算の場合、以下の処理をするアセンブリ言語のコードを出力させればよいです。(4., 5.の部分はx86版とは異なります。また、論文とチュートリアルでは、スタック・メモリに保存する値が逆になっています。ここではチュートリアルに合わせています)

1. expr0 の計算をし、a0に保存する
2. a0を、スタック・メモリに保存する
3. expr1 の計算をし、a0に保存する
4. t0(一時変数用)レジスタに、2でスタック・メモリに保存した値を代入する
5. a0に、t0を加算する

この処理は、以下のようになります。(この影響で、emit-expr、define-primitiveや、emit-exprの呼び出し側の修正が必要になります。)

```scheme
(define-primitive (fx+ si arg1 arg2)	; siは、stack indexの略。siが指す先は、空き領域にしてから呼び出す事
  (emit-expr si arg1)
  (emit "	sw a0, ~s(sp)" si)	; 結果をスタックに一時退避
  (emit-expr (- si wordsize) arg2)
  (emit "	lw t0, ~s(sp)" si)	; スタックに退避した値をt0に復元
  (emit "	add a0, a0, t0"))
```

次に、stack indexの導入の影響で必要になった修正をしていきます。

```scheme
(define (emit-expr si expr)
  (cond
   ((immediate? expr) (emit-immediate expr)) ; 即値の場合は、siを必要としない。他はsiを必要とする処理を呼び出す可能性がある
   ((if? expr)        (emit-if si expr))
   ((and? expr)       (emit-and si expr))
   ((or? expr)        (emit-or si expr))
   ((primcall? expr)  (emit-primcall si expr))
   (else (error "imvalid expr: ~a" expr))))
```

これで、emit-if 等の修正が必要になります。ここでは、emit-if、 emit-primcall、 emit-programのみを記載します。

```scheme
(define (emit-if si expr)
  (let ((alt-label (unique-label))
	(end-label (unique-label)))
    (emit-expr si (if-test expr))
    (emit "	addi a0, a0, ~s" (- bool_f))
    (emit "	beqz a0, ~a" alt-label)
    (emit-expr si (if-conseq expr))
    (emit "	j ~a" end-label)
    (emit "~a:" alt-label)
    (emit-expr si (if-altern expr))
    (emit "~a:" end-label)))

(define (emit-primcall si expr)
  (let ((prim (car expr))
	(args (cdr expr)))
    (apply (primitive-emitter prim) si args)))

(define (emit-program expr)
  (emit "	.text")
  (emit "	.globl scheme_entry")
  (emit "	.type scheme_entry, @function")
  (emit "scheme_entry:")
  (emit-expr (- wordsize) expr)
  (emit "	ret"))
```

残っている、define-primitive について修正します。

```scheme
(define-syntax define-primitive
  (syntax-rules ()
    ((_ (prime-name si arg* ...) body body* ...)
     (begin
       (putprop 'prime-name '*is-prime* #t)
       (putprop 'prime-name '*arg-count
		(length '(arg* ...)))
       (putprop 'prime-name '*emmiter*
		(lambda (si arg* ...)
		  body body* ...))))))
```