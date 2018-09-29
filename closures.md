s# クロージャ

## lambda特殊形式から、code特殊形式へ

以下のような式において、fは、引数(m)をとって、lambda式が置かれているコードの環境にあるn(=12)を足して返す手続きです。

```scheme
(let ((n 12))
  (let ((f (lambda (m) (fx+ n m))))
    (f 100)))
```

このfのように、

* 環境(つまりn=12)
* (lambda (m) (fx+ n m))の手続き

がセットになったものを、クロージャと呼びます。ここで、(lambda (m) (fx+ n m))において、nはmのように、手続き呼び出しても値が代入されず、空いている(free)状態になるので自由変数(free variable)と呼ばれます。

このような、自由変数を明示的に示す特殊形式を、このコンパイラ独自にcode形式として以下のように定義する事にします。

```scheme
(code (m) (n) (fx+ n m))

;; 書式
(code (<引数> ...) (<自由変数> ...) (<本体>))
```

これは、lambdaの形式の引数列と、本体の間に、自由変数列を付け加えた形の書式です。

そして、

* 環境(つまりn=12)
* (lambda (m) (fx+ n m))の手続き

のようなクロージャを作る特殊形式として、以下を本コンパイラ独自に定義します。くどいようですが、codeとclosureは、Shemeの仕様にはありません。あくまで、本コンパイラ内部でしか通用しません。

```scheme
(closure (code (m) (n) (fx+ n m)) n)

;; 書式
(closure <code> <自由変数> ...)
```

この書式をどうやってコンパイルするかはひとまず置いておいて、これらの特殊形式を使って、一番最初の式を表すと以下のようになります。

```scheme
(let ((n 12))
  (let ((f (closure (code (m) (n)
                      (fx+ n m))
		    n)))
    (f 100)))
```												
												
このようになると、何が嬉しいかと言うと、以下のように、code式の部分をletrecでのlambda式と同じく式の外部にだして、アセンブラの関数callのように扱えるようになります。
												
```scheme										
(labels ((f-code_0 (code (m) (n) (fx+ n m))))	
  (let ((n 12))									
    (let ((f (closure f-code_0 n)))				
      (f 100)))									
```												
												
ただし、lambda特殊形式とcode特殊形式では、手続きの呼び出す時の呼び出しの規約を変更します。lambda特殊形式の場合は、スタックを以下のように使って引数を渡していました。
			   		     						
```												
     +--------------------+
     |                    |
     | 空き                |
     |                    |
     +--------------------+
     | 引数2               |
     +--------------------+
     | 引数1               |
     +--------------------+
     | 空き(戻りアドレス用)   |  
     +--------------------+
     |                    |　　<-- 呼び出し時のスタックポインタ
												
```												
												
code特殊形式では、以下のようにスタックに加えて、ヒープ領域とa1レジスタを使います。
												
```												
     +-------------------+       |                 |
     |                   |       |                 |
     | 空き               |       +-----------------+
     |                   |       | 手続きのアドレス    |   <-- a1レジスタのポイント先
     +-------------------+       +-----------------+
     | 引数2              |       | 自由変数          |
     +-------------------+       +-----------------+
     | 引数1              |       |                 |
     +-------------------+       |                 |
     | 空き(戻りアドレス用) |       |                 |
     +-------------------+       |                 |
     |                   |       |                 |
                                                      
              スタック                     ヒープ

```

## クロージャ・オブジェクトの生成

前項で、クロージャをサポートするには

1. 手続きをlambda形式からcode形式に変換して
2. closure手続きでヒープにクロージャ・オブジェクトを作成し
3. 手続き呼び出し時には、2.で作成したクロージャ・オブジェクトのアドレスをa1レジスタを設定する
4. code形式になった手続き側では、引数をスタックから、自由変数をクロージャ・オブジェクトから参照して処理を行う

ようにすればよい事が分りました。1.の変換処理の実装は大変なので、ひとまず2.から始めて、3.へと進み、最後に1.を実装するようにします。

```scheme
;;;; クロージャ・オブジェクト関連
(define closuretag  #x02)		; クロージャ・オブジェクトタグ

;;; クロージャ特殊形式を作成します。
(define (make-closure label free-vars)
  (cons 'closure (cons label free-vars)))

;;; クロージャかどうかを返します
(define (closure? expr)
  (tagged-form? 'closure expr))

;;; 
(define (emit-closure si env expr)
  (let ((label (cadr expr))
	(free-vars (cddr expr)))
    (emit-heap-alloc (* (+ (length free-vars) 1) wordsize))
    (emit "	la t0, ~s" label)
    (emit "	sw t0, 0(a0)")
    (unless (null? free-vars)
	    (emit "	mv t0, a0")	; しばらくは、t0がクロージャ・オブジェクトの開始アドレスを指す
	    (let loop ((free-vars free-vars)
		       (count 1))
	      (unless (null? free-vars)	; 自由変数があれば、評価してヒープに保存
		      (emit-variable-ref si env (car free-vars))
		      (emit "	sw a0, ~s(t0)" (* count wordsize))
		      (loop (cdr free-vars) (+ count 1))))
	    (emit "	mv a0, t0"))	; クロージャ・オブジェクトの開始アドレスを戻す
    (emit "	ori a0, a0, ~s" closuretag)))
```

## 手続き呼び出し処理の変更

ここでは、前項の

3. 手続き呼び出し時には、2.で作成したクロージャ・オブジェクトのアドレスをa1レジスタを設定する

処理を実装します。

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
  (let ((target-proc (proc (car expr) env)))
    (cond
     ((not tail)
      (emit-arguments (- si (* 2 wordsize)) (cdr expr))
      (when (not target-proc)		; クロージャの手続き呼び出しの場合
	    (emit-expr si env (car expr))
	    (emit "	sw a1, ~s(sp)" si)
	    (emit "	mv a1, a0")
	    (emit-heap-load (- closuretag)))
      (emit-adjust-base si)
      (cond
       ((not target-proc)
	(emit-call))
       (else
	(emit-call target-proc)))
      (emit-adjust-base (- si))
      (when (not target-proc)
	    (emit "	lw a1, ~s(sp)" si)))
     (else				; tail
      (emit-arguments si (cdr expr))
      (when (not target-proc)
	    (emit-expr si env (car expr))
	    (emit "	mv a1, a0"))
      (move-arguments si (- (+ si wordsize)) (cdr expr))
      (when (not target-proc)
	    (emit "	mv a0, a1")
	    (emit-heap-load (- closuretag)))
      (cond
       ((not target-proc)
	(emit-jmp-tail))
       (else
	(emit-jmp-tail target-proc)))))))

(define (proc expr env)
  (and (variable? expr)
       (let ((val (lookup expr env)))
	 (and (symbol? val) val))))

(define (emit-call . labels)
  (cond
   ((null? labels)
    (emit "    lw t0, 0(a0)")
    (emit "    jalr t0"))
   (else
    (emit "	call ~a" (car labels)))))

(define (emit-jmp-tail . labels)
  (emit "	addi sp, sp, ~s" wordsize)
  (cond
   ((null? labels)
    (emit "	jr a0"))
   (else
    (emit "	j ~a" (car labels)))))
```

## code形式の手続き

ここでは、

4. code形式になった手続き側では、引数をスタックから、自由変数をクロージャ・オブジェクトから参照して処理を行う

の部分を実装します。

まず、emit-lambdaが 以下のemit-codeに変更になります。

```scheme
;;;; code特殊形式
(define (emit-code env)
  (lambda (expr label)
    (emit-function-header label)
    (emit "	addi sp, sp, ~s" (- wordsize))
    (emit "	sw ra, 0(sp)")
    (let ((formals (cadr expr))
	  (free-vars (caddr expr))
	  (body (cadddr expr)))
      (extend-env-with (- wordsize) env formals
		       (lambda (si env)
			 (close-env-with wordsize env free-vars
					 (lambda (env)
					   (emit-tail-expr si env body))))))))

;;; 手続き呼び出しの引数で環境を拡張して、kを実行します。
;; lvars 引数のリスト
;; k 拡張された環境で実行したい手続き? thunk?
(define (extend-env-with si env lvars k)
  (if (null? lvars)
      (k si env)
      (extend-env-with (next-stack-index si)
		       (extend-env (car lvars) si env)
		       (cdr lvars)
		       k)))

;;; 自由変数で環境を拡張して、kを実行します。 (closure対応に必要)
;; offset クロージャ・オブジェクトの開始アドレスからのオフセット
;; lvars 自由変数のリスト
(define (close-env-with offset env lvars k)
  (if (null? lvars)
      (k env)
      (close-env-with (+ offset wordsize)
		      (extend-env (car lvars) (free-var offset) env)
		      (cdr lvars)
		      k)))
```

手続き内での引数や、自由変数の参照方法を修正します。

```scheme
;;; 自由変数を作成します。
;; offset クロージャ・オブジェクト内でのオフセット
(define (free-var offset)
  (list 'free (- offset closuretag)))

;;; 変数が自由変数かどうかを判定します。
;; var 判定対象変数
(define (free-var? var)
  (tagged-form? 'free var))

;;;
(define (emit-variable-ref si env var)
  (cond
   ((lookup var env)
    (let ((v (lookup var env)))
      (cond
       ((free-var? v)
	(emit "	lw a0, ~s(a1)" (cadr v)))
       ((number? v)
	(emit-stack-load v))
       ((symbol? v)
	(emit-closure si env (make-closure v '())))
       (else (error "emit-variable-ref. "
		    (format #t "looked up unknown value ~s for var ~s" v var))))))
   (else (error "emit-variable-ref. " (format "undefined variable ~s" var)))))
```

closure特殊形式の追加や、 emit-variable-ref の修正に合わせて、 emit-any-expr も修正します。

```scheme
(define (emit-any-expr si env tail expr)
  (cond
   ((immediate? expr) (emit-immediate expr) (emit-ret-if tail)) ; 即値の場合は、si、envを必要としない。
   ((variable? expr)  (emit-variable-ref si env expr) (emit-ret-if tail))
   ((closure? expr)   (emit-closure si env expr) (emit-ret-if tail))
   ((if? expr)        (emit-if si env tail expr))
   ((and? expr)       (emit-and si env expr) (emit-ret-if tail))
   ((or? expr)        (emit-or si env expr) (emit-ret-if tail))
   ((let? expr)       (emit-let si env tail expr))
   ((let*? expr)      (emit-let* si env tail expr))
   ((begin? expr)    (emit-begin si env tail expr))
   ((primcall? expr)  (emit-primcall si env expr) (emit-ret-if tail))
   ((app? expr env)   (emit-app si env tail expr))
   (else (error "imvalid expr: " expr))))
```

## lambda形式からcode形式への変換

ここでは、

1. 手続きをlambda形式からcode形式に変換して

の処理を実装します。

```scheme
;;; code特殊形式を使った式に変換して、クロージャに対応します
;;; top-envと、labels特殊形式のリストを、返します。
(define (closure-convertion expr)
  (let ((labels '())
	(top-env '())
	(top-procs '()))
    (define (transform-letrec letrec-expr)
      (let ((top-bindings		; letの変数名とラベルを結び付ける
	     (map (lambda (binding)
		    (list (car binding) (unique-label)))
		  (cadr letrec-expr))))
	(set! top-env (make-initial-env top-bindings))
	(set! top-procs (map car top-bindings))
	(for-each (lambda (lvar-lambda-bind lvar-label-bind)
		    (transform (cadr lvar-lambda-bind) (cadr lvar-label-bind)))
		  (cadr letrec-expr) top-bindings)
	(transform (caddr letrec-expr))))
    (define (transform expr . label)
      (cond
       ((lambda? expr)
	(let ((label (or (and (not (null? label)) (car label)) ; labelが指定されていなかったらlabelを生成
			 (unique-label)))
	      (free-vars (filter (lambda (v)
				   (not (member v top-procs)))
				 (get-free-vars expr))))
	  (set! labels
		(cons (list label (make-code (cadr expr)
					     free-vars
					     (transform (caddr expr))))
		      labels))
	  (make-closure label free-vars)))
       ((any-let? expr)
	(list (car expr)
	      (map (lambda (binding)
                     (list (car binding) (transform (cadr binding))))
                   (let-bindings expr))
	      (transform (let-body expr))))
       ((list? expr)
	(map transform expr))
       (else
	expr)))
    (let* ((body (if (letrec? expr)
		     (transform-letrec expr)
		     (transform expr))))
      (list (list 'labels labels body) top-env))))

;;; let系形式のどれかか、どうかを返します。
(define (any-let? expr)
  (and (pair? expr)
       (member (car expr) '(let let* letrec))))


(define (make-code formals free-vars body)
  (list 'code formals free-vars body))

;;; 式の中から自由変数を取得します。
(define (get-free-vars expr)
  (cond
   ((and (variable? expr) (not (special? expr)))
    (list expr))
   ((lambda? expr)
    (filter (lambda (v)
	      (not (member v (cadr expr))))
	    (get-free-vars (caddr expr))))
   ((let? expr)
    (append (append-map get-free-vars (map cadr (let-bindings expr)))
	    (filter (lambda (v)
		      (not (member v (map car (let-bindings expr)))))
		    (get-free-vars (let-body expr)))))
   ((let*? expr)
    (if (null? (let-bindings expr))
	(get-free-vars (let-body expr))
	(append (get-free-vars (cadr (car (let-bindings expr))))
		(filter (lambda (v)
			  (not (eq? v (car (car (let-bindings expr))))))
			(get-free-vars (list 'let* (cdr (let-bindings expr))
					     (let-body expr)))))))
   ((list? expr)
    (append-map get-free-vars expr))
   (else '())))

;;; 特殊形式、プリミティブのシンボルかどうかを判定します。
(define (special? symbol)
  (or (member symbol '(if begin let let* letrec lambda closure))
      (primitive? symbol)))

;;; lamda特殊形式かどうかを返します。
(define (lambda? expr)
  (tagged-form? 'lambda expr))
```

## code特殊形式を使用する

最後に、 closure-convertion を呼び出すように修正します。

```scheme
(define (emit-program program)
  (emit-function-header "scheme_entry")
  (emit "	addi sp, sp, ~s" (- (* wordsize 3)))
  (emit "	sw ra, 0(sp)")
  (emit "	sw s0, ~s(sp)" wordsize)
  (emit "	sw a1, ~s(sp)" (* wordsize 2))
  (emit "	mv s0, a0")		; heapの空きアドレスは、s0レジスタに保存する。
  (emit "	call L_scheme_entry")
  (emit "	lw ra, 0(sp)")
  (emit "	lw s0, ~s(sp)" wordsize)
  (emit "	lw a1, ~s(sp)" (* wordsize 2))
  (emit "	addi sp, sp, ~s" (* wordsize 3))
  (emit "	ret")
  (emit-top (closure-convertion program)))

(define (emit-top top)
  (emit-labels (car top) (cadr top)))

(define (emit-labels labels-expr env)
  (let* ((bindings (cadr labels-expr))
	 (labels (map car bindings))
	 (codes (map cadr bindings)))
    (for-each (emit-code env) codes labels)
    (emit-scheme-entry (caddr labels-expr) env)))
```