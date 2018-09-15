# 条件式(Conditional Expressions)

## ジャンプ先ラベル 生成関数

条件式では、条件が成立しない場合の処理部へのジャンプ、条件成立時の処理部から、条件式の最後へのジャンプが必要になります。

ジャンプ先の指定には、通常ラベルを使います。(現在位置から相対的アドレスでもジャンプする事もできるが、ラベルを使った方が人間には読みやすい)

ここでは、プログラム全体で唯一のラベルを生成する関数を作成します。(Gnu Assembler等は、ローカルラベルの機能があり、それを使うなら必要ないはず)

```scheme
(define unique-label
  (let ((count 0))
    (lambda ()
      (let ((L (format "L_~s" count)))
	(set! count (+ count 1))
	L))))
```

## if形式

if形式は、(if <条件式(test)> <条件成立時の式(conseq)>　<不成立時の式(altern)>) の形になっているので以下のような処理が必要です。

```
	条件判定処理
	条件不成立に、L_1へジャンプ
	条件成立時の処理(coneq)
	L_2へ、ジャンプ
L_1:
	条件不成立時の処理(altern)
L_2:    # if形式の終了位置(ここから後は、別の処理になる)
```

つまり、上記のようにラベルやジャンプを加えながら、処理のアセンブラのコードを出力すればよい事になります。

では、手始めに、コンパイラで一番重要な emit-expr を修正していきます。といっても、一行追加するだけです。

```scheme
(define (emit-expr expr)
  (cond
   ((immediate? expr) (emit-immediate expr))
   ((if? expr)        (emit-if expr))
   ((primcall? expr)  (emit-primcall expr))
   (else (error "imvalid expr"))))
```

次に重要な、 emit-if を実装します。

```scheme
(define (emit-if expr)
  (let ((alt-label (unique-label))
	(end-label (unique-label)))
    (emit-expr (if-test expr))
    (emit "	addi a0, a0, ~s" (- bool_f))
    (emit "	beqz a0, ~a" alt-label)
    (emit-expr (if-conseq expr))
    (emit "	j ~a" end-label)
    (emit "~a:" alt-label)
    (emit-expr (if-altern expr))
    (emit "~a:" end-label)))
```

そして、 if? を実装します。単純に、式がリストで、最初がifかどうかを判定するだけです。

```scheme
(define (if? expr)
  (and (pair? expr) (eq? (car expr) 'if)))
```

あとは、未実装の if-test 、 if-conseq 、 if-altern を実装していくだけです。と言っても、if形式のS式の該当する部分を取り出すだけです。

```scheme
(define (if-test expr)
  (cadr expr))

(define (if-coneq expr)
  (caddr expr))

(define (if-altern expr)
  (cadddr expr))
```

以上でif形式の完成です。

### and条件式

チュートリアルの方では、 and の実装方法についての説明が書いてあるので、実装する。

まず、 emit-expr に andの条件を追加

```
(define (emit-expr expr)
  (cond
   ((immediate? expr) (emit-immediate expr))
   ((if? expr)        (emit-if expr))
   ((and? expr)       (emit-and expr))
   ((primcall? expr)  (emit-primcall expr))
   (else (error "imvalid expr: ~a" expr))))
```

あとは、and の引数の数に応じた処理を追加

```scheme
(define (and? expr)
  (and (pair? expr) (eq? (car expr) 'and)))

(define (emit-and expr)
  (let ((pred-len (length (cdr expr))))
    (cond
     ((= pred-len 0)
      (emit "	li a0, ~s" bool_t))	;引数なしなら常に真
     ((= pred-len 1)
      (emit-primcall (list 'not (cadr expr))) ; まず、(not test)の式に変換して評価する
      (emit "	xori a0, a0, ~s" (ash 1 bool_bit))) ; a0は偽かどうかの値なので、ビット反転でnotを演算する
     (else
      ;; (and test test* ...) => (if test (and test* ...) #f)と変換して処理
      (emit-if (list 'if (cadr expr)
		         (cons 'and (cddr expr))
		         #f))))))
```

or も同様に実装します。
