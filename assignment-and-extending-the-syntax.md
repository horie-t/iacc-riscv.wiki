# 代入(Assignment)、文法の拡張(Extending the Syntax)

ここでは、

1. 文法拡張によるlet等のリファクタリングや、新たな特殊形式の導入
2. set!による代入、および代入を処理するための内部の文法拡張

を扱います。

## 文法の拡張

let*やletrecはletに、condやandはifの入れ子にという様に、多くの特殊形式は、基本的な特殊形式に変換する事ができます。これによってemit-xxxxのような手続きを減らす事ができます。次にやる、set!の処理の簡略化に大いに貢献するというのが、このタイミングでの導入の本当の理由ですが。

```scheme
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
     ((let? expr)
      (make-let
       (let-kind expr)
       (map (lambda (binding)
	      (bind (lhs binding) (transform (rhs binding) bound-vars)))
	    (let-bindings expr))
       (transform (let-body)
		  (append (map lhs (let-bindings expr)) bound-vars))))
     ((let*? expr)
      (transform
       (if (null? let-bindings)
	   (let-body expr)
	   (make-let
	    'let
	    (list (car (let-bindings expr)))
	    (make-let
	     'let*
	     (cdr (let-bindings expr))
	     (let-body expr))))
       bound-vars))
     ((letrec? expr)
      (transform
       (make-let
	'let
	(map (lambda (binding)
	       (bind (lhs binding) '#f))
	     (let-bindings expr))
	(make-body
	 (append
	  (map (lambda (binding)
		 (make-set! (lhs binding) (rhs binding)))
	       (let-body-seq expr)))))
       bound-vars))
     ((tagged-form? 'and expr)
      (cond
       ((null? (cdr expr))
	#t)
       ((null? (cddr expr))
	(transform (cadr expr) bound-vars))
       (else
	(transform
	 (list 'if (cadr expr)
	           (cons 'and (cddr expr))
		   #f)
	 bound-vars))))
     ((tagged-form? 'or expr)
      (cond
       ((null? (cdr expr))
	#f)
       ((null? (cddr expr))
	(transform (cadr expr) bound-vars))
       (else
	(transform
	 (list 'let (('one (cadr expr))
		     ('thunk ('lambda () (cons 'or (cddr expr)))))
	       ('if 'one
		    'one
		    ('thunk)))
	 bound-vars))))
     ((tagged-form? 'when expr)
      (transform
       (list 'if (cadr expr)
	         (make-begin cddr expr)
	         #f)
       bound-vars))
     ((tagged-form? 'unless expr)
      (transform
       (append (list 'when ('not cadr expr))
	       (cddr expr))
       bound-vars))
     ((tagged-form? 'cond expr)
      (transform
       (let* ((conditions (cdr expr))
	      (first-condition (car conditions))
	      (first-test (car first-condition))
	      (first-body (cdr first-condition))
	      (rest (if (null? (cdr conditions))
			#f
			(cons 'cond (cdr conditions)))))
	 (cond
	  ((and (eq? first-test 'else) (not (member 'else bound-vars)))
	   (make-begin first-body))
	  ((null? first-body)
	   (list 'or first-test rest))
	  (else
	   (list 'if first-test
		 (make-begin first-body)
		 rest))))
       bound-vars))
     ((list? expr)
      (map (lambda (e)
	     (transform e bound-vars))
	   expr))
     (else
      expr)))
  transform expr '())
```

## set!での代入

set!で値を代入する場合手続き呼び出しの引数の場合は、単純にスタックの値を書き換えるだけで済みます。

ですが、現在の実装では、以下のように2つのClosuerによって同一の自由変数が参照されている場合に問題が発生します。

```scheme
(let ((f (lambda (c)
	   (cons (lambda (v) (set! c v))
		 (lambda () c)))))
  (let ((lambda-pair (f 0)))
    ((car lambda-pair) 12)
    ((cdr lambda-pair))))
```

この式は、以下のようにコンパイラ内部で変換され、2つのクロージャができています。

```scheme
(labels ((f_1 (code (c) () (cons (closure c_1 c)    ; 1つ目のクロージャ
				 (closure c_2 c)))) ; 2つ目のクロージャ
	 ((c_1 (code (v) (c) (set! c v)))) 
	 ((c_2 (code () (c) c))))	   
  (let ((lambda-pair (f_1 0)))		; 実際に2つのクロージャが生成されるタイミング
    ((car lambda-pair) 12)
    ((cdr lambda-pair))))
```

ここで、2つのクロージャのcは、別々のクロージャオブジェクト内部の値としてコピーされています。ですので、1つ目のクロージャでset!を使ってcの値を変更しても、2つ目のクロージャでは、その影響を受けない実装になっています。

この状態だと都合が悪いので、このようにset!によって変更される値cは、ヒープ領域に独立したオブジェクトとして保存しておき、2つのクロージャは、同じものを参照(ポイント)するようにしておくように変更します。

この変更のために、コンパイル処理の最初に、

1. どの変数が同じものを指しているのか分かるように、引数も含めて、変数名の重複がないようにする。この変換処理をα変換と呼びます。
2. set!によって変更されるクロージャの自由変数を調べ、その自由変数はヒープ領域のオブジェクトになるようし、ヒープ領域のオブジェクトをset!で変更したり、参照するようにする

処理を追加します。

## α変換

```scheme
;;; α変換(変数をユニークにする)
(define (alpha-conversion expr)
  (define (transform expr env)
    (cond
     ((variable? expr)
      (or (lookup expr env)
	  (error "alpha-conversion: " (format #t "undefined variable ~s" expr))))
     ((lambda? expr)			; lamdaの引数名をユニークにする
      (let ((new-env (bulk-extend-env	; lambdaの引数に対応するユニークな名前を環境に追加
		      (lambda-formals expr)
		      (map unique-name (lambda-formals expr))
		      env)))
	(make-lambda			; ユニークな名前を使って、lambda式を作り直す
	 (map (lambda (v)
		(loopup v new-env))
	      (lambda-formals expr))
	 (transform (lambda-body expr new-env)))))
     ((let? expr)			; letのbindされる変数名をユニークにする
      (let* ((lvars (map lhs (let-bindings expr)))
	     (new-env (bulk-extend-env
		       lvars
		       (map unique-name lvars)
		       env)))
	(make-let
	 'let
	 (map (lambda (binding)
		(bind (lookup (lhs binding) new-env)
		      (transform (rhs binding) env))))
	 (transform (let-body expr) new-env))))
     ((and (list? expr) (not (null? expr)) (special? (car expr)))
      (cons (car expr) (map (lambda (e)
			      (transform e env))
			    (cdr expr))))
     ((list? expr)
      (map (lambda (e)
	     (transform e env))
	   expr))
     (else
      expr)))
  (transform expr (make-initial-env '())))

;;; ユニーク変数生成
;; 重複のない、変数名を返します。
(define unique-name
  (let ((counts '()))  ; 既に出現した名前と、出現回数の連想リスト。例: ((x . 1) (a . 3) (cnt . 2))
    (lambda (name)
      (let ((entry (assv name counts)))
	(cond
	 (entry
	  (let* ((count (cdr entry))
		 (new-name (string->symbol (format "~s_~s" name count))))
	    (set-cdr! entry (+ count 1))
	    new-name)))
	 (else
	  (set! counts (cons (cons name 1) counts))
	  name)))))

```

## set!の導入

set!の対象になる自由変数はxを (x . #f) のようにペアに変え、ヒープ領域で各クロージャから共有するようにします。

```scheme
;;; 代入処理の変換
(define (assignment-conversion expr)
  (let ((assigned '()))			; set!対象の変数名のリスト
    ;; set!対象リストに変数名を追加
    (define (set-variable-assigned! v)
      (unless (member v assigned)
	      (set! assigned (cons v assigned))))
    ;; set!対象リストに追加済みかどうか
    (define (variable-assigned v)
      (member v assigned))
    ;; 式の中のset!対象の変数を、対象リストに追加します。
    (define (mark expr)
      (when (set? expr)
	    (set-variable-assigned! (set-lhs expr)))
      (when (list? expr) (for-each mark expr)))
    (define (transform expr)
      (cond
       ((set? expr)
	(list 'set-car! (set-lhs expr) (transform (set-rhs expr))))
       ((lambda? expr)
	(let ((vars (filter variable-assigned (lambda-formals expr))))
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
       ((let? expr)
	(make-let
	 'let
	 (map (lambda (binding)
		(let ((var (lhs binding))
		      (val (transform (rhs binding))))
		  (bind var
			(if (variable-assigned var)
			    (list 'cons val #f)
			    val))))
	      (let-bindings expr))
	 (transform (let-body expr))))
       ((list? expr) (map transform expr))
       ((and (variable? expr) (variable-assigned expr))
	(list 'car expr))
       (else
	expr)))
    (mark expr)
    (transform expr)))
```

## その他の修正

前述の変換処理に伴って必要な既存処理の修正をします。

クロージャの変換処理では、top-envとtop-procsが不要になります。

```scheme
(define (closure-convertion expr)
  (let ((labels '()))
    (define (transform expr . label)
      (cond
       ((lambda? expr)
	(let ((label (or (and (not (null? label)) (car label)) ; labelが指定されていなかったらlabelを生成
			 (unique-label)))
	      (free-vars (get-free-vars expr)))
	  (set! labels
		(cons (bind label (make-code (cadr expr)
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
      (make-let 'labels labels body))))
```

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
  (emit-labels (all-conversions program)))

;;; コンパイル前の変換処理
(define (all-conversions expr)
  (closure-convertion (assignment-conversion (alpha-conversion (macro-expand expr)))))


```