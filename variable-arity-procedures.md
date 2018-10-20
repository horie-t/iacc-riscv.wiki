# 可変長引数の手続き(Variable-arity Procedures)

Schemeでは、可変長引数の手続きは以下のように定義され、使用します。

```scheme
(let ((f (lambda (a b . c) (vector a b c))))
  (f 1 2 3 4))
```

「(a b . c)」のように、最後の引数cの前に、 「.」を付けて定義します。こうすると、cは3番目以降の引数のリストになります。上記の例では、aが1、bが2、cがリストの(3 4)となります。

このような可変長引数を扱うには、

1. 呼び出し元は、今まで通り引数をスタックに積み、呼び出し先に対して引数の数(arity)の情報を渡す
2. 呼び出し先の側では、スタックに積まれた可変長の部分の引数をリストに変換してから、手続きの本体を実行する

ようにする必要があります。ここで、引数の数はa0レジスタに設定する事にすると、上記の例では以下の図のような処理になります。

```		      						  
   |                 |            |                 |          |               |
   |                 |            |                 |          +---------------+         -+
   +-----------------+            +-----------------+          |      4        | <---+    |
   |       4         |            |                 |          +---------------+     |    | consセル
   +-----------------+            +-----------------+          |      ()       |     |    |
   |       3         |            |       ---------------+     +---------------+     |   -+
   +-----------------+            +-----------------+    +---> |      3        |     |    |
   |       2         |     =>     |       2         |          +---------------+     |    | consセル
   +-----------------+            +-----------------+          |      ---------------+    | 
   |       1         |            |       1         |          +---------------+         -+
   +-----------------+            +-----------------+          |               |
   | (戻りアドレス用)  |            |  戻りアドレス   　 |         |               |
   +-----------------+            +-----------------+          |               |
   |                 |            |                 |          |               |

   呼び出し前のスタック                  呼び出し先の
                                        本体実行前のスタック                ヒープ: (3 4)のリストが確保される

      a0レジスタ: 4
```		     					   	  			  			 

では、実装していきましょう。

まずは、呼び出し元で、a0レジスタに引数の数を設定します。ジャンプする直前の処理が変わるだけです。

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
    (emit-expr si env (car expr))
    (emit "	sw a1, ~s(sp)" si)
    (emit "	mv a1, a0")
    (emit-heap-load (- closuretag))
    (emit-adjust-base si)
    (emit-call)
    (emit "	mv t0, a0")
    (emit "	addi a0, a0, ~s" (length (cdr expr)))
    (emit "	jalr t0")
    (emit-adjust-base (- si))
    (emit "	lw a1, ~s(sp)" si))
   (else    
    (emit-arguments si (cdr expr))
    (emit-expr (- si (* wordsize (length (cdr expr)))) env (car expr))
    (emit "	mv a1, a0")
    (emit-jmp-tail))))
    (emit "	mv t0, a0")
    (emit "	li a0, ~s" (length (cdr expr)))
    (emit "	lw ra, 0(sp)")
    (emit "	addi sp, sp, ~s" wordsize)
    (emit "	jr t0"))))

(define (code-formals expr)
  (cadr expr))
  
(define (code-bound-variables expr)
  (formals-to-vars (code-formals expr)))

(define (code-free-variables expr)
  (caddr expr))

(define (code-body expr)
  (cadddr expr))

(define (code-vararg? expr)
  (not (list? (code-formals expr)))
```

次に、呼び出し先に、可変長引数の手続きの場合に可変長部分の引数をリストに変更してから、手続き本体を実行するように、処理を追加します。

```scheme
(define (emit-code env)
  (lambda (expr label)
    (emit-function-header label)
    (emit "	addi sp, sp, ~s" (- wordsize))
    (emit "	sw ra, 0(sp)")
    (let ((formals (cadr expr))
	  (free-vars (caddr expr))
	  (body (cadddr expr)))
      (extend-env-with (- wordsize) env formals
    (let ((bound-variables (code-bound-variables expr))
	  (free-vars (code-free-variables expr))
	  (body (code-body expr)))
      (when (code-vararg? expr)
	    (let ((start-label (unique-label))
		  (fill-label (unique-label))
		  (loop-label (unique-label)))
	      (emit "	mv t0, a0")	; 引数の数(arity)はt0として扱う
	      (emit-immediate '())	; 残余引数のリストの末尾をa0にセット
	      (emit "	li t1, ~s" (- (length bound-variables) 1))
	      (emit "	ble t0, t1, ~s" fill-label) ; 残余引数がない場合へ(本来はt0<t1はエラー)
	      ;; 残余引数をリスト化する
	      (emit-label loop-label)
	      (emit "	li t1, ~s" (length bound-variables))
	      (emit "	blt t0, t1, ~s" start-label)
	      (emit "	slli t0, t0, ~s" wordshift) ; スタックポインタを一時的に引数の最上位に変更して作業したい
	      (emit "	sub sp, sp, t0")
	      (emit-stack-save (next-stack-index 0)) ; a0をスタックに積む(ループの最初は())
	      (emit-stack-save-t0 (next-stack-index (next-stack-index 0))) ; cons呼び出し前にt0をスタックに退避
	      (emit-cons 0)		; スタックの引数の最後尾2つをconsを使ってリスト化していく
	      (emit-stack-save 0)	; 引数はconsオブジェクトを参照するようにする
	      (emit-stack-load-t0 (next-stack-index (next-stack-index 0)))
	      (emit "	add sp, sp, t0") ;スタックポインタを元に戻す
	      (emit "	srai t0, t0, ~s" wordshift)
	      (emit "	addi t0, t0, -1")
	      (emit "	j ~s" loop-label)
	      ;; 残余引数を空リストにセットする 
	      (emit-label fill-label)
	      (emit "	addi t0, t0, 1")
	      (emit "	slli t0, t0, ~s" wordshift)
	      (emit "	sub sp, sp, t0")
	      (emit-stack-save 0)	; 既にa0に()がセットされている
	      (emit "	add sp, sp, t0")
	      ;; 手続き本体開始
	      (emit-label start-label)))
      (extend-env-with (- wordsize) env bound-variables
		       (lambda (si env)
			 (close-env-with wordsize env free-vars
					 (lambda (env)
 					   (emit-tail-expr si env body))))))))
```

この手続きの、補助手続きを実装します。

```scheme
;;; lambda式の可変長引数の部分(ドット・リスト)をリストに変換します。
(define (formals-to-vars formals)
  (cond
   ((list? formals)
    formals)
   ((pair? formals)
    (cons (car formals) (formals-to-vars (cdr formals))))
   (else
    (list formals))))

;;; lambda式の可変長引数のリストに変換して返します。
(define (lambda-vars expr)
  (formals-to-vars (lambda-formals expr)))

(define (map-formals f formals)
  (cond
   ((list? formals)
    (map f formals))
   ((pair? formals)
    (cons (f (car formals)) (map-formals f (cdr formals))))
   (else
    (f formals))))
```

その他、可変長化した影響を受けるコード修正します。

```scheme
;;; 式の中から自由変数を取得します。
(define (get-free-vars expr)
  (cond
;; (中略)
   ((lambda? expr)
    (filter (lambda (v)
	      (not (member v (lambda-vars expr))))
	    (get-free-vars (lambda-body expr))))
;; (後略)
```

```scheme
;;; マクロ変換
(define (macro-expand expr)
  (define (transform expr bound-vars)
    (cond
     ((set? expr)
      (make-set! (set-lhs expr) (transform (set-rhs expr) bound-vars)))
     ((lambda? expr)
      (make-lambda
       (lambda-formals expr)
       (transform (lambda-body expr)
		  (append (lambda-formals expr) bound-vars))))
		  (append (lambda-vars expr) bound-vars))))
;; (後略)
```

```scheme
;;; α変換(変数をユニークにする)
(define (alpha-conversion expr)
  (define (transform expr env)
    (cond
;; (中略)
     ((lambda? expr)			; lamdaの引数名をユニークにする
      (let ((new-env (bulk-extend-env	; lambdaの引数に対応するユニークな名前を環境に追加
		      (lambda-vars expr)
		      (map unique-name (lambda-vars expr))
		      env)))
	(make-lambda			; ユニークな名前を使って、lambda式を作り直す
	 (map-formals (lambda (v)
			(lookup v new-env))
		      (lambda-formals expr))
	 (transform (lambda-body expr) new-env))))
;; (後略)
```

```scheme
;;; 代入処理の変換
;;; (set!の対象になる自由変数はxを (x . #f) のようにペアに変え、ヒープ領域で各クロージャから共有する)
(define (assignment-conversion expr)
  (let ((assigned '()))			; set!対象の変数名のリスト
    (define (transform expr)
      (cond
;; (中略)
       ((lambda? expr)
	(let ((vars (filter variable-assigned (lambda-formals expr))))
	(let ((vars (filter variable-assigned (lambda-vars expr))))
	  (make-lambda
	   (lambda-formals expr)
	   (if (null? vars)
 	       (transform (lambda-body expr))
 	       (make-let
 		'let
 		(map (lambda (v)
 		       (bind v (list 'cons v #f)))
 		     vars)
 		(transform (lambda-body expr)))))))
;; (後略)
```

vector手続きが必要になるので、以下の形で仮実装しておきます。

```
;;; コンパイル前の変換処理
(define (all-conversions expr)
  (closure-convertion (lift-constants (assignment-conversion (alpha-conversion (macro-expand (library-hack expr)))))))

;; 14ステップで正式なものとなるまでのライブラリの仮実装
(define (library-hack expr)
  `(letrec ((length (lambda (lst)
		      (if (null? lst)
			  0
			  (fxadd1 (length (cdr lst))))))
	    (vector (lambda args
		      (let ((v (make-vector (length args))))
			(letrec ((fill (lambda (index args)
					 (unless (null? args)
						 (vector-set! v index (car args))
						 (fill (fx+ index 1) (cdr args))))))
			  (fill 0 args)
			  v)))))
     ,expr))
```
