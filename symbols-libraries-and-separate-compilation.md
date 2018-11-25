# シンボル、ライブラリ、分割コンパイル(Symbols, Libraries, and Separate Compilation)

## ライブラリ、分割コンパイル

現在の実装では、基本演算のコンパイルは直接アセンブリの命令を出力していました。この方法は、pair?のような単純な基本演算にはあっていましたが、lengthやmapのような複雑な基本演算をコンパイルしようとすると、大変な手間になります。

現在は、vectorやlengthのように、ユーザーのコードをletrecで包むライブラリを作る方法を取っています。この方法だとユーザーのコードとライブラリのコードが混ざってしまって、コンパイル結果の確認がしにくくなります。

ですので、ライブラリを別ファイルに作成し、独立したファイルとしてコンパイルし、ユーザーのコードと後でリンクするようにします。

まずは、現在のライブラリのコードを別ファイルにします。lib.scmというファイルを作成し、以下の内容を記述します。(については後述)

```scheme
(define-lib-primitive (length lst)
  (if (null? lst)
      0
      (fxadd1 (length (cdr lst)))))

(define-lib-primitive (fill args setop)
  (letrec ((rec (lambda (index args)
                  (unless (null? args)
			  (setop index (car args))
			  (rec (fxadd1 index) (cdr args))))))
    (rec 0 args)))

(define-lib-primitive (vector . args)
  (let ((v (make-vector (length args))))
    (fill args (lambda (index arg) (vector-set! v index arg)))
    v))

(define-lib-primitive (string . args)
  (let ((s (make-string (length args))))
    (fill args (lambda (index arg) (string-set! s index arg)))
    s))

(define-lib-primitive (list . args)
  args)
```

define-lib-primitiveは、define-primitiveと、類似した形で定義されます。

```scheme
;;; ライブラリの定義保持用のグローバル変数
(define lib-primitives '())

;;; ライブラリのプリミティブを定義します。
(define-syntax define-lib-primitive
  (syntax-rules ()
    ((_ (prim-name arg* ...) body body* ...)
     (begin
       (set! lib-primitives (cons 'prim-name lib-primitives))
       (putprop 'prim-name '*is-lib-prim* #t)
       (putprop 'prim-name '*arg-count*
		(length '(arg* ...)))
       (putprop 'prim-name '*lib-code*
		(make-lambda '(arg* ...) (make-begin '(body body* ...))))))
    ((_ (prim-name . varargs) body body* ...)
     (begin
       (set! lib-primitives (cons 'prim-name lib-primitives))
       (putprop 'prim-name '*is-lib-prim* #t)
       (putprop 'prim-name '*arg-count* 0)
       (putprop 'prim-name '*vararg* #t)
       (putprop 'prim-name '*lib-code*
		(make-lambda 'varargs (make-begin '(body body* ...))))))))

;;; ライブラリをロード
(load "lib.scm")

;;; ライブラリのプリミティブかどうかを判定します。
;; @param x 判定対象。
(define (lib-primitive? x)
  (and (symbol? x) (getprop x '*is-lib-prim*)))

;;; ライブラリのプリミティブのコード部分を返します。
;; @param x プリミティブ
(define (lib-primitive-code x)
  (or (getprop x '*lib-code*)
      (error "lib-primitive-code:" (format #t "primitive ~s has no lib code; ~s" x))))
```

ライブラリのプリミティブを呼び出ししているコードについては、コンパイル前の変換処理で、その旨の注釈のコードを追加するようにします。(この注釈を見て、emitの処理を変化させます)

```scheme
;;; ライブラリのプリミティブ呼び出しである注釈(primitive-ref)を追加
(define (annotate-lib-primitives expr)
  (define (transform expr)
    (cond
     ((and (variable? expr) (lib-primitive? expr)) `(primitive-ref ,expr))
     ((list? expr) (map transform expr))
     (else expr)))
  (transform expr))

;;; コンパイル前の変換処理
(define (all-conversions expr)
  (closure-convertion (annotate-lib-primitives (lift-constants (assignment-conversion (alpha-conversion (macro-expand expr)))))))

(define (all-lib-conversions expr)
  (closure-convertion (annotate-lib-primitives (assignment-conversion (alpha-conversion (macro-expand expr))))))
```

ライブラリのコンパイル処理は以下のようになります。インタプリタのプロンプトで、手動で(compile-library)を入力してコンパイルします。

```scheme
;;; ライブラリのコンパイル
(define (compile-library)
  (with-output-to-file (path "lib.s")
    (lambda ()
      (emit-library))))

;;; ライブラリのアセンブリ表現を出力します。
(define (emit-library)
  (define (emit-library-primitive prim-name)
    (let ((labels (all-lib-conversions (lib-primitive-code prim-name))))
      (emit-labels labels (lambda (expr env)
			    ((emit-code env #t) (make-code '() '() expr) (primitive-alloc prim-name))))
      ;; ユーザーが上書き定義をしなければ、bssセクションに変数を確保。0に初期化される。
      (emit ".global ~s" prim-name)
      (emit ".comm ~s, 4, 4" prim-name)
      (emit "")))
  (for-each emit-library-primitive lib-primitives))
```

ライブラリのコンパイル結果は、プリミティブ1つにつき、以下の形式のものが1つ出力されます。XXXXは、実際には、lengthやvectorになります。

```nasm
# L_0はglobal宣言しないので、ユーザーのコードのアセンブリ・ファイルからはアクセスできない
L_0:
# (ここにプリミティブの処理内容が出力される)
	ret

	.text
	.global list_alloc
	.type list_alloc, @function
XXXX_alloc:  # プリミティブをクロージャとして返却する関数
	addi sp, sp, -4
	sw ra, 0(sp)
	mv a0, s0
	addi s0, s0, 8
	la t0, L_0      # L_0のアドレスを読み込み
	sw t0, 0(a0)
	ori a0, a0, 2   # クロージャに変換する
	lw ra, 0(sp)
	addi sp, sp, 4
	ret
.global XXXX  # XXXX_allocが返すクロージャをキャッシュする領域。キャッシュの設定は呼び出し側で行う。
.comm XXXX, 4, 4
```

このようにすると、メモリの内容は以下のようになります。

```
   アドレス    
    L_0      | プリミティブの実体のコード         |
             |       :                          |
             |       :                          |
             |       :                          |
             |       :                          |
             |       :                          |
  XXXX_alloc | L_0をクロージャに変換するコード    |
             |       :                          |
             |       :                          |
             |       :                          |
             |       :                          |
             |       :                          |


    XXXX     | L_0を呼び出すクロージャオブジェクト |
```

ユーザーのコードに対して、L_0を公開せず、以下のようにクロージャ・オブジェクトのアドレスを公開しているのは、ユーザー側のコードで上書き定義ができるようにするためです。

```nasm
.global XXXX  # XXXX_allocが返すクロージャをキャッシュする領域。キャッシュの設定は呼び出し側で行う。
.comm XXXX, 4, 4
```

このようにすると、普段はリンカでリンクされるタイミングでXXXXが0で初期化されるグローバル変数として定義されますが、ユーザーのコードで、XXXXの関数が定義されると、グローバル変数は確保されなくなります。

primitive-refが追加されたコードは、以下のようにコンパイルされます。

```scheme
(define-primitive (primitive-ref si env label)
  (let ((done-label (unique-label)))
    ;; ユーザー定義のプリミティブがあれば、labelアドレスの値は0ではない。
    ;; 定義がない時はlabelはリンカによってBSSセクションに確保され、0で初期化される。
    ;; 0でない時はdone-labelへ行き、何もしない
    (emit "	la t0, ~s" label)
    (emit "	lw a0, 0(t0)")
    (emit "	bnez a0, ~s" done-label)
    (emit-adjust-base si)
    (emit "	call ~a" (primitive-alloc label))
    (emit-adjust-base (- si))
    (emit "	la t0, ~s" label)	; 
    (emit "	sw a0, 0(t0)")		; 手続きオブジェクトをlabelにキャッシュ
    (emit-label done-label)))

(define (primitive-alloc lable)
  (string->symbol (format "~a_alloc" lable)))
```

関数のラベルにglobalを付ける場合と付けない場合があるので、emit-codeを以下のようにglobal?引数を取るように修正します。

```scheme
;;; code形式のアセンブリ表現を出力する手続きを返します
;; @param env
;; @param global? ファイル外に公開するか
;;
;; @return code形式の式と、そのlabelを引数に取ってアセンブリ表現を出力する手続き
(define (emit-code env global?)
  (lambda (expr label)
    ((if global? emit-function-header emit-label) label)
;;; 中略    
      (extend-env-with (- wordsize) env bound-variables
		       (lambda (si env)
			 (close-env-with wordsize env free-vars
					 (lambda (env)
					   (emit-tail-expr si env body))))))))

(define (emit-labels labels-expr k)
  (let* ((bindings (let-bindings labels-expr))
	 (labels (map car bindings))
	 (codes (map cadr bindings))
	 (env (make-initial-env '())))
    (for-each (emit-code env #f) codes labels)
    (k (labels-body labels-expr) env)))
```

他に影響を受ける処理を修正します。

```scheme
(define (special? symbol)
  (or (member symbol '(if begin let lambda closure set! quote))
      (primitive? symbol)
      (lib-primitive? symbol)))

(define (get-free-vars expr)
  (cond
;; 中略
   ((let? expr)
    (append (append-map get-free-vars (map cadr (let-bindings expr)))
	    (filter (lambda (v)
		      (not (member v (map car (let-bindings expr)))))
		    (get-free-vars (let-body expr)))))
   ((tagged-form? 'primitive-ref expr) '())
   ((list? expr)
;; 中略
   (else '())))

(define (emit-program program)
  (emit-function-header "scheme_entry")
;; 中略  
  (emit "	ret")
  (emit-labels (all-conversions program) emit-scheme-entry))
```

アセンブリ言語のファイルが増えたので、Makeファイルを修正します。
```
$(TARGET): stst.s lib.s runtime.c
	$(CC) -Wno-int-to-pointer-cast -T link.ld -o $@ $^
```
