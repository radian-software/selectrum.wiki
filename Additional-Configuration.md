This page lists examples of additional configuration that might be useful with selectrum.

# Configure [amx](https://github.com/DarwinAwardWinner/amx)

```elisp
(amx-mode 1)
(setq amx-backend 'selectrum)
```
# Configure [orderless](https://github.com/oantolin/orderless)

```elisp
(setq selectrum-refine-candidates-function #'orderless-filter)
(setq selectrum-highlight-candidates-function #'orderless-highlight-matches)
```
For details how to configure the matching styles see the project [README](https://github.com/oantolin/orderless/blob/master/README.org).



