# ローカル変数(Local Variables)

前ステップで、スタックに中間結果を保存できるようになりました。

スタックを利用すれば、let形式でローカル変数の定義や、ローカル変数の参照を行う事ができるようになります。let形式は以下のような形の構文です。

```scheme
(let ((a (fx* 4 4))
      (b (fx* 3 3)))
  (fx+ a b))
```

a、bには、それぞれ、(fx* 4 4)、(fx* 3 3)の結果の、16、9が代入され、(fx+ a b)は(fx+ 16 9)と置き換えられて、式の結果は25になります。

## letの出力

aや、bのような中間結果をスタックに保存しておいて、変数名とスタックのインデックスの関係を保持しておけば、後で参照する事ができます。このような関係を保持するものを環境(environment)とします。これをスタック インデックス(si)のと同様に、コンパイラに追加します。

```scheme
(define (emit-expr si env expr)
  (cond
   ((immediate? expr) (emit-immediate expr)) ; 即値の場合は、si、envを必要としない。他はsiを必要とする処理を呼び出す可能性がある
   ((variable? expr)  (emit-variable-ref env expr))
   ((if? expr)        (emit-if si env expr))
   ((and? expr)       (emit-and si env expr))
   ((or? expr)        (emit-or si env expr))
   ((let? expr)       (emit-let si env expr))
   ((primcall? expr)  (emit-primcall si env expr))
   (else (error "imvalid expr: " expr))))
```

envは、変数名とsiのリストのリストで、上記のletの場合、 ((a -8) (b -16))のようになります。

envについては、以下の処理が可能です。

```scheme
;;; 環境を生成します。
;; bindings 初期値。 '((a -8) (b -9))のような、シンボル、スタック・インデックスのリストのリスト。
;;    何もなければ空リストを渡す
(define (make-initial-env bindings)
  bindings)

;;; 環境に変数を追加します。
;; var 変数のシンボル
;; si スタック・インデックス
;; env 変数を追加する環境
(define (extend-env var si env)
  (cons (list var si) env))

;;; 環境から変数の値のスタック・インデックスを検索します
(define (lookup var env)
  (cond
   ((assv var env)
    (cadr (assv var env)))
   (else #f)))
```

このenv関連の手続きをつかって、letを処理していきます。まずは、 emit-let は以下のようになります。

```scheme
(define (emit-let si env expr)
  (define (process-let bindings si new-env)
    (cond
     ((null? bindings)
      (emit-expr si new-env (let-body expr)))
     (else
      (let ((b (car bindings)))
	(emit-expr si env (cadr b))
	(emit-stack-save si)
	(process-let (cdr bindings)
		     (next-stack-index si)
		     (extend-env (car b) si new-env))))))
  (process-let (let-bindings expr) si env))
```

ここで、 emit-stack-save 、 next-stack-index は前ステップにも存在していた処理を以下のように手続き化したものです。一緒に、emit-stack-loadも定義しておきます。

```scheme
(define (emit-stack-save si)
  (emit "	sw a0, ~s(sp)" si))

(define (emit-stack-load si)
  (emit "	lw a0, ~s(sp)" si))
  
(define (next-stack-index si)
  (- si wordsize))
```

次に、未実装の let? 、 let-bindings 、 let-body を実装します。

```scheme
(define (let? expr)
  (and (pair? expr) (eq? (car expr) 'let)))

(define (let-bindings expr)
  (cadr expr))

(define (let-body expr)
  (caddr expr))
```

後は、envの引数が増えた手続きを修正していきます。

## 変数の参照

一旦、前節の最初に戻って、 variable? 、 emit-variable-ref の実装に移ります。

```scheme
(define (variable? expr)
  (symbol? expr))

(define (emit-variable-ref env var)
  (cond
   ((lookup var env)
    (let ((val (lookup var env)))
      (cond
       ((number? val)
	(emit-stack-load val))
       (else (error "emit-variable-ref. "
		    (format #t "looked up unknown value ~s for var ~s" val var))))))))
```
