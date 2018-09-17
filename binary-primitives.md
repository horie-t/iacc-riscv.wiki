# 二項基本演算(Binary Primitives)

## スタック・メモリの導入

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

## 既存コードの修正

次に、stack indexの導入の影響で必要になった修正をしていきます。(プログラム全域に影響のでる修正です)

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

## 自動テストの導入

前項で、大掛かりなコード修正をしてしまいました。こうなると、今までに実装した部分がちゃんと動けるのか不安になってきていまいます。とはいえ、前ステップまでにやっていたテストをもう一度手作業でやる気にはなりません。

### 1つのテストケースの自動テスト

前ステップまでは、コードを修正する度に、

1. make cleanで前回の出力を削除しておく
2. `(emit-program '(fx+ 1 2))` の部分を修正
3. make を実行。kawaで、アセンブリ言語のファイル(stst.s)を生成し、gccでコンパイルしてstst実行ファイルを生成している。
4. make run を実行。spikeで、ststファイルを実行
5. spikeの出力「3\n」を目視で確認

していました。まずは最初に以下のような手続きを作成します。

1. '(fx+ 1 2)と"3\n"のように、テストする式と、期待する出力の2つの引数を受け取る
2. '(fx+ 1 2)を使って、stst.sファイルを生成する
3. stst.sとruntime.cを元に、stst を生成する
4. spikeで、ststを実行し、出力結果をstst.outに保存
5. stst.outのファイルの内容と"3\n"とが同じかを比較する

まずは、2.の部分を処理する手続きを作成します。

```scheme
(define (compile-program expr)
  (with-output-to-file (path "./stst.s")
    (lambda ()
	(emit-program expr))))
```

次に、3.、 4.の部分を作成します。

```scheme
(define (build)
  (unless (zero? (process-exit-wait (run-process "make stst --quiet")))
	  (error "Could not build target.")))

(define (execute)
  (unless (zero? (process-exit-wait (run-process out-to: (path "./stst.out")
						 "spike pk ./stst > ./stst.out")))
	  (error "Produced program exited abnormally.")))
```

5.の部分を作成します。

```scheme
(define (validate expected-output)
  (let ((executed-output (path-data (path "stst.out"))))
    (unless (string=? expected-output executed-output)
	    (error "Output mismatch for expected ~s, got ~s." 
		   expected-output executed-output))))
```

最後に、1.から5.の処理を呼びだす手続きを作成します。

```scheme
(define (test-one expr expected-output)
  (compile-program expr)
  (build)
  (execute)
  (validate expected-output))
```

以下のように呼び出せば、テストを1つ実行できます。

```scheme
(test-one '(fx+ 4 2) "6\n")
```

### 複数テストケースの自動テスト

1つのテスト・ケースの実行ができたら、テスト・ケースのリストを作成して、繰り返し呼び出すだけです。

```scheme
(define (test-all)
  (for-each (lambda (test-case)
	      (format #t "TestCase: ~a ..." (car test-case))
	      (flush-output-port)
	      (test-one (cadr test-case) (caddr test-case))
	      (format #t " ok.\n"))
	      ;; テストケースは、テスト名、テストする式、期待値のリスト
	    '(("primitive posi num" 1 "1\n")
	      ("primitive zero num" 0 "-1\n")
	      ("fx+ " (fx+ 4 2) "6\n")
	      ;;; 以下テストケースが続く
	      )))
```

## スタック・メモリ 領域外アクセスの検出

チュートリアルに説明がありますが、省略。