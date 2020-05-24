This page lists examples of additional configuration that might be useful with selectrum. 

Examples which show how to integrate selectrum with other packages only present the basic configuration needed to make use of them. You will need to look at the respective projects READMEs to checkout their other configuration options.

# Configuration for [amx](https://github.com/DarwinAwardWinner/amx)

```elisp
(setq amx-backend 'selectrum)
```
# Configuration for [orderless](https://github.com/oantolin/orderless)

```elisp
(setq selectrum-refine-candidates-function #'orderless-filter)
(setq selectrum-highlight-candidates-function #'orderless-highlight-matches)
```




