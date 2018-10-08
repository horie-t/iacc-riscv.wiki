# 複合定数(Complex Constants)

Schemeでは、以下の式は真を返さないといけません。

```scheme
(let ((f (lambda () (quote (1 . "H")))))
  (eq? (f) (f)))
```

ですが、現在のコンパイラの実装では、(f)が評価される度に、新しいヒープ領域のオブジェクトが返ってくるために偽となります。Schemeでは、quoteを使われたオブジェクトは定数となって、同じ値の定数同士のeq?での比較は真である事が求められています。

これを実装する方法の一つに、以下のように、quoteの式をプログラムの最上位に繰り上げる(lifting)形に変換する方法があります。

```scheme
(let ((tmp0 (quote (1 . "H"))))
  (let ((f (lambda () tmp0)))
    (eq? (f) (f))))
```

このように定数のオブジェクトの生成自体は1回だけにして、常に同じオブジェクトが返るようにすれば、eq?は真になります。(ただし、この方法は、(lambda () tmp0)のようにclosureの生成が増えてしまうので、ヒープ領域に必要なメモリの量が増えてしまう欠点があります。)

変換は、以下のようにして行います。

```scheme
(define (lift-constants expr)
  (let ((constants '()))
    (define (transform expr)
      (cond
       ((and (quote? expr) (assoc expr constants))
	(cadr (assoc expr constants)))
       ((quote? expr)
	(set! constants (cons (list expr (unique-name 'c)) constants))
	(cadr (assoc expr constants)))
       ((string? expr)
	(transform `(quote ,expr)))
       ((list? expr)
	(map transform expr))
       (else expr)))
    (let ((t-expr (transform expr)))
      (if (null? constants)
	  expr
	  (make-let
	   'let
	   (map (lambda (val-cst)
		  (bind (cadr val-cst) (car val-cst)))
		constants)
	   t-expr)))))
```

この変換処理を前処理の中に組込みます。

```scheme
(define (all-conversions expr)
  (closure-convertion (lift-constants (assignment-conversion (alpha-conversion (macro-expand expr))))))
```

quoteのコンパイル処理は以下のようになります。

```scheme
(define (quote? expr)
  (tagged-list 'quote expr))

(define (quote-expr expr)
  (cadr expr))

(define (emit-quote si env expr)
  (cond
   ((immediate? expr) (emit-immediate expr))
   ((pair? expr)
    (emit-quote si env (car expr))
    (emit-stack-save si)
    (emit-quote (next-stack-index si) env (cdr expr))
    (emit-stack-save (next-stack-index si))
    (emit-cons si))
   ((vector? expr)
    (emit-expr si env (vector-length expr))
    (emit-stack-save si)
    (emit-make-vector si)
    (emit-stack-save si)
    (let loop ((index 0))
      (unless (= index (vector-length expr))
	      (emit-quate (next-stack-index si) env (vector-ref expr index))
	      (emit-stack-save (next-stack-index si))
	      (emit-stack-load si)
	      (emit "	addi a0, a0, ~s" (* wordsize (+ index 1)))
	      (emit-stack-to-heap (next-stack-index si) (- vectortag))
	      (loop (+ index 1))))
    (emit-stack-load si))
   ((string? expr)
    (emit-expr si env (string-length expr))
    (emit-stack-save si)
    (emit-make-string si)
    (emit-stack-save si)
    (let loop ((index 0))
      (unless (= index (string-length expr))
	      (emit "	addi a0, a0, ~s" (if (= index 0) wordsize 1))
	      (emit "	li t0, ~s" (char->integer string-ref expr index))
	      (emit "	sb t0, ~s(a0)" (- stringtag))
	      (loop (+ index 1)))
      (emit-stack-load si)))
   (else (error "emit-quote: don't know how to quote" expr))))
```

その他の、quoteの導入に伴って影響を受ける部分を修正します。

```scheme
(define (emit-any-expr si env tail expr)
  (cond
   ((immediate? expr) (emit-immediate expr) (emit-ret-if tail)) ; 即値の場合は、si、envを必要としない。
   ((variable? expr)  (emit-variable-ref si env expr) (emit-ret-if tail))
   ((closure? expr)   (emit-closure si env expr) (emit-ret-if tail))
   ((if? expr)        (emit-if si env tail expr))
   ((let? expr)       (emit-let si env tail expr))
   ((begin? expr)     (emit-begin si env tail expr))
   ((quote? expr)     (emit-quote si env (quote-expr expr) (emif-ref-if tail)))
   ((primcall? expr)  (emit-primcall si env expr) (emit-ret-if tail))
   ((app? expr env)   (emit-app si env tail expr))
   (else (error "imvalid expr: " expr))))

(define (special? symbol)
  (or (member symbol '(if begin let lambda closure set! quote)) ; quoteを追加
      (primitive? symbol)))

(define-primitive (make-string si env length)
  (emit-expr-save si env length)
  (emit-make-string si))

(define (emit-make-string si)
  (emit "	srai a0, a0, ~s" fxshift)
  (emit "	addi a0, a0, ~s" wordsize)
  (emit-heap-alloc-dynamic)
  (emit-stack-to-heap si 0)
  (emit "	ori a0, a0, ~s" stringtag))

(define-primitive (make-vector si env length)
  (emit-expr-save si env length)
  (emit-make-vector si))

(define (emit-make-vector si)
  (emit "	addi a0, a0, ~s" (ash 1 fxshift)) ; 要素数+1のセルを確保する。+1はlengthデータ保存用
  (emit "	slli a0, a0, ~s" wordshift)	  ; 要素数 -> バイト数へ変換
  (emit-heap-alloc-dynamic)
  (emit-stack-to-heap si 0)
  (emit "	ori a0, a0, ~s" vectortag))

(define-primitive (cons si env arg1 arg2)
  (emit-binop si env arg1 arg2)
  (emit-stack-save (next-stack-index si))
  (emit-cons si))

(define (emit-cons si)
  (emit-heap-alloc pairsize)
  (emit "	ori a0, a0, ~s" pairtag)
  (emit-stack-to-heap si (- paircar pairtag))
  (emit-stack-to-heap (next-stack-index si) (- paircdr pairtag)))
```