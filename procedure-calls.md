# 手続き呼び出し(Procedure Calls)

ここからは、チュートリアルが細かいところは記載しなくなってきて難しくなってきます。

かといって、HEADのコードを見れば分かるというものでもありません。どちらかと言うと、コミット・ログを見た方がわかりやすいかもしれません。

ここでは、letrec の内部での手続きの呼び出しを実装します。ただし、この letrec はScheme標準とは異なり、バインディングには、以下のようにlambda式をバインディングする仕様になっています。

```
<Program> -> <Expr>
          | (letrec ((lvar <Lambda>) ...) <Expr>)
```

手続き呼び出しでは、ローカル変数の扱いの時以上に、スタックに注意が必要です。手続きの呼び出し時には、呼び出し側が以下のように、呼び出される側に必要な引数をセットします。(この時、手続きから戻るためのアドレスを退避するための空き領域を用意してから、引数をスタックにセットします。)

```
               +----------------+                             +----------------+
               |                |                             |                |
               |   空き         |                             |   空き          |
               |                |                             |                |
               +----------------+                             +----------------+
               | 引数3          |                             | 引数3           |
               +----------------+                             +----------------+
               | 引数2          |                             | 引数2           |
               +----------------+                             +----------------+
               | 引数1          |                             | 引数1           |
               +----------------+                             +----------------+
 呼び出し前は空  |(戻りアドレス用)   |      =>     stack pointer  |戻りアドレス      |
               +----------------+                             +----------------+
               | ローカル変数3   |                              |                |
               +----------------+                             |                |
 ローカル変数    | ローカル変数2   |                              |  使用済み       |
               +----------------+                             |                |
               | ローカル変数1   |                              |                |
               +----------------+                             |                |
 stack pointer | 戻りアドレス    |                              |                |
               +----------------+                             +----------------+

                   呼び出し前                                     呼び出し後
```

呼び出された側は、まず、スタックの空き領域に戻りアドレスをセットします。この戻りアドレスは、手続き呼び出しの実行時に、CPUによってraレジスタに自動的にセットされます。

この点に注意しながら、手続きおよび、手続きの呼び出し処理を実装していきます。

まず最初に、emit-program の修正から。手続きのラベルの出力用の手続きに置き換えます。そして、mainからの呼び出しから、Schemeの処理の間に1クッション入れておきます。letrecではない場合は、ラッパー手続きができただけの状態です。

```scheme
(define (emit-program program)
  (emit-function-header "scheme_entry")
  (emit "	addi sp, sp, ~s" (- wordsize))
  (emit "	sw ra, 0(sp)")
  (emit "	call L_scheme_entry")
  (emit "	lw ra, 0(sp)")
  (emit "	addi sp, sp, ~s" wordsize)
  (emit "	ret")
  (cond
   ((letrec? program) (emit-letrec program))
   (else
    (emit-scheme-entry program ()))))

(define (emit-function-header f)
  (emit "	.text")
  (emit "	.globl ~a" f)
  (emit "	.type ~a, @function" f)
  (emit-label f))

(define (emit-scheme-entry expr env)
  (emit-function-header "L_scheme_entry")
  (emit "	addi sp, sp, ~s" (- wordsize))
  (emit "	sw ra, 0(sp)")
  (emit-expr (- wordsize) env expr)
  (emit "	lw ra, 0(sp)")
  (emit "	addi sp, sp, ~s" wordsize)
  (emit "	ret"))
```

emit-letrec は、以下のようになります。

```scheme
(define (letrec? expr)
  (and (pair? expr) (eq? (car expr) 'letrec)))

(define (emit-letrec expr)
  (let* ((bindings (let-bindings expr))
	 (lvars (map car bindings))
	 (lambdas (map cadr bindings))
	 (labels (unique-labels lvars))
	 (env (bulk-extend-env lvars labels ())))
    (for-each (emit-lambda env) lambdas labels)
    (emit-scheme-entry (let-body expr) env)))
```

上記では、
1. lambda式と、lambda式がバインディングされるシンボルを取りだす
2. シンボルから、ユニークなラベルを作成して、envを作成する
3. emit-lambdaで 手続きの定義を出力する
4. emit-scheme-entryで、最初の処理内容を出力する
ようにしています。

次に、emit-expr を letrec で定義したlvarの手続き呼び出しに対応させるため、app? の行を追加します。

```scheme
(define (emit-expr si env expr)
  (cond
   ((immediate? expr) (emit-immediate expr))
   ((variable? expr)  (emit-variable-ref env expr))
   ((if? expr)        (emit-if si env expr))
   ((and? expr)       (emit-and si env expr))
   ((or? expr)        (emit-or si env expr))
   ((let? expr)       (emit-let si env expr))
   ((let*? expr)      (emit-let* si env expr))
   ((primcall? expr)  (emit-primcall si env expr))
   ((app? expr env)   (emit-app si env expr))
   (else (error "imvalid expr: " expr))))
```

手続き呼び出しの処理は以下の通りです。lambda式とバインディングされているシンボルか、どうかの判定はenvの中にシンボルが定義されているかどうかで判定します。

```
(define (app? expr env)
  (and (list? expr) (not (null? expr)) (lookup (car expr) env)))

(define (emit-app si env expr)
  (define (emit-arguments si args)
    (unless (null? args)
      (emit-expr si env (car args))
      (emit-stack-save si)
      (emit-arguments (- si wordsize) (cdr args))))
  (emit-arguments (- si (* 2 wordsize)) (cdr expr))
  (emit-adjust-base si)
  (emit-call (lookup (car expr) env))
  (emit-adjust-base (- si)))
```

emit-appは、

1. emit-arguments を使って引数をスタックに積む
2. スタック・ポインタを次にローカル変数で使った分だけ調整する
3. 手続きを呼び出す
4. スタック・ポインタを元に戻す

ようにしています。

最後に、emit-lambda を実装して、手続きの実体を作成します。

```scheme
(define (emit-lambda env)
  (lambda (expr label)
    (emit-function-header label)
    (emit "	addi sp, sp, ~s" (- wordsize))
    (emit "	sw ra, 0(sp)")
    (let ((fmls (lambda-formals expr))
	  (body (lambda-body expr)))
      (let f ((fmls fmls)
	      (si (- wordsize))
	      (env env))
	(cond
	 ((null? fmls)
	  (emit-expr si env body)
	  (emit "	lw ra, 0(sp)")
	  (emit "	addi sp, sp, ~s" wordsize)
	  (emit "	ret"))
	 (else
	  (f (cdr fmls)
	     (- si wordsize)
	     (extend-env (car fmls) si env))))))))

(define (lambda-formals expr)
  (cadr expr))

(define (lambda-body expr)
  (caddr expr))
```

これは、

1. 通常の手続きの定義と同様に、ラベルを出力して、戻りアドレスをスタックに退避する
2. この手続きの引数のためのenvの設定を行う。値そのものは呼び出し側で設定されているので、引数名とsiの対応付けだけを行う
3. envの設定が終わったら、本体の処理を行う

ようにしています。

以上で、letrecの実装は完了です。