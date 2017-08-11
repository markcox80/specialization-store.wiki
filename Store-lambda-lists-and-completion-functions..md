Issue #1 highlights an inconsistency between store lambda lists and completion functions.

The intent of completion functions was to allow store functions to evaluate arbitrary initialization forms.

The expansion returned by `EXPAND-STORE` in Issue #1 should be something like
```lisp
(funcall (funcall (lambda (a b)
                    (+ a b))
                  (store-value-completion-function (find-store 'example)))
         1)
```