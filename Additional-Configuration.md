This page lists examples of additional configuration that might be useful with selectrum.

# Configure [amx](https://github.com/DarwinAwardWinner/amx)

```elisp
(amx-mode 1)
(setq amx-backend 'selectrum)
```
# Configure [orderless](https://github.com/oantolin/orderless)

```elisp
(setq completion-styles '(orderless))
(setq selectrum-refine-candidates-function #'orderless-filter)
(setq selectrum-highlight-candidates-function #'orderless-highlight-matches)
```

Orderless comes with many additional options to configure matching styles. See its README for that.



