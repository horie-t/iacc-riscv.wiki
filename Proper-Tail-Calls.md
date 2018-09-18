# 末尾呼び出し最適化(Proper Tail Calls)

前ステップで手続きを呼び出す事ができるようになりました。

この手続き呼び出しは呼び出しの度に、戻りアドレス、引数、ローカル変数の分だけ、スタックを消費します。例えば、以下のような式の場合、10回の呼び出しの分だけスタックを消費します。

```scheme
(letrec ((factorial (lambda (n result)
	 	      (if (fx= n 1)
		 	  result
			  (factorial (fx- n 1) (fx* n result))))))
  (factorial 10 1))
```

ですが、　(factorial (fx- n 1) (fx* n result)) でfactorialを呼び出す時点で、nやresultの引数のデータは不要になります。ですので、この時にスタックの状態が以下のようになっていると、スタックを消費しません。

```
               +----------------+                     +----------------+
               |                |                     |                |
               |   空き          |                     |   空き         |
               |                |                     |                |
               +----------------+                     |                |
               | result(再帰分)  |                     |                |
               +----------------+                     |                |
               | n(再帰分)       |                     |                |
               +----------------+                     |                |
 呼び出し前は空  |(戻りアドレス用)   |      =>            |                 |
               +----------------+                     +----------------+
 ローカル変数    | result         |                     | result(再帰分)  |
               +----------------+                     +----------------+
               | n              |                     | n(再帰分)       |
               +----------------+                     +----------------+
 stack pointer | 戻りアドレス     |                     | 戻りアドレス     |
               +----------------+                     +----------------+

                    最適化前                                最適化後
```

では、最適化を進めていきましょう。

手続きの呼び出しは emit-app で行っているので、まず、ここを修正します。

```scheme
(define (emit-app si env tail expr)
  ;;; 呼び出し先の引数をスタックに積む
  (define (emit-arguments si args)
    (unless (null? args)
      (emit-expr si env (car args))
      (emit-stack-save si)
      (emit-arguments (- si wordsize) (cdr args))))
  ;;; 末尾呼び出しの場合は、引数を自分の関数のスタックに移動する
  ;; delta 移動量
  (define (move-arguments si delta args)
    (unless (or (= delta 0) (null? args))
      (emit-stack-load si)
      (emit-stack-save (+ si delta))
      (move-arguments (- si wordsize) delta (cdr args))))
  (cond
   ((not tail)
    (emit-arguments (- si (* 2 wordsize)) (cdr expr))
    (emit-adjust-base si)
    (emit-call (lookup (car expr) env))
    (emit-adjust-base (- si)))
   (else
    (emit-arguments si (cdr expr))
    (move-arguments si (- si) (cdr expr))
    (emit-jmp (lookup (car expr) env)))))

(define (emit-jmp label)
  (emit "	addi sp, sp, ~s" wordsize)
  (emit "	j ~a" label))
```
emit-epxr を修正します。手続きの引数の数が多くなってきたので、末尾かどうかの違いが分かるラッパー手続きを作成します。末尾では、call命令ではなくj命令でジャンプします。また、戻りアドレスは、呼び出し先で呼び出し元の戻りアドレスと同じ値が上書きされます。

```scheme
(define (emit-expr si env expr)
  (emit-any-expr si env #f expr))

(define (emit-tail-expr si env expr)
  (emit-any-expr si env #t expr))

;;; 式をコンパイルします。
;; si スタック・インデックス(stack index)
;; env 環境(environment)。変数や関数の名前と、アクセスするための位置情報のリスト
;; tail 式が手続きの末尾(tail)かどうか。
;; expr コンパイルする式(expression)
(define (emit-any-expr si env tail expr)
  (cond
   ((immediate? expr) (emit-immediate expr) (emit-ret-if tail)) ; 即値の場合は、si、envを必要としない。
   ((variable? expr)  (emit-variable-ref env expr) (emit-ret-if tail))
   ((if? expr)        (emit-if si env tail expr))
   ((and? expr)       (emit-and si env expr) (emit-ret-if tail))
   ((or? expr)        (emit-or si env expr) (emit-ret-if tail))
   ((let? expr)       (emit-let si env tail expr))
   ((let*? expr)      (emit-let* si env tail expr))
   ((primcall? expr)  (emit-primcall si env expr) (emit-ret-if tail))
   ((app? expr env)   (emit-app si env tail expr))
   (else (error "imvalid expr: " expr))))

(define (emit-ret-if tail)
  (when tail
	(emit "	lw ra, 0(sp)")
	(emit "	addi sp, sp, ~s" wordsize)
	(emit "	ret")))
```

あとは、この修正が影響する部分を修正するだけです。例として、emit-ifの修正を記載しておきます。

```scheme
(define (emit-if si env tail expr)
  (let ((alt-label (unique-label))
	(end-label (unique-label)))
    (emit-expr si env (if-test expr))
    (emit "	addi a0, a0, ~s" (- bool_f))
    (emit "	beqz a0, ~a" alt-label)
    (emit-any-expr si env tail (if-conseq expr))
    (if (not tail) (emit "	j ~a" end-label))
    (emit "~a:" alt-label)
    (emit-any-expr si env tail (if-altern expr))
    (emit "~a:" end-label)))
```

