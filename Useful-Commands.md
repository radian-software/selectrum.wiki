# Kill Ring

This is a command to replace the default `yank-pop`. It lets you choose in the `kill-ring`:

``` elisp
;; Ref: https://www.gnu.org/software/emacs/manual/html_node/eintr/yank.html
(defun my-yank-pop (&optional arg)
  "Paste a previously killed string.
With just \\[universal-argument] as ARG, put point at beginning,
and mark at end.  Otherwise, put point at the end, and mark at
the beginning without activating it.

This is like `yank-pop'.  The differences are:

- This let you manually choose a candidate to paste.

- This doesn't delete the text just pasted if the previous
  command is `yank'."
  (interactive "P")
  (let* ((selectrum-should-sort-p nil)
         (text nil))
    (setq text
          (completing-read "Yank: "
                           (cl-remove-duplicates
                            kill-ring :test #'equal :from-end t)
                           nil 'require-match))
    (unless (eq last-command 'yank)
      (push-mark))
    (setq last-command 'yank)
    (setq yank-window-start (window-start))
    (when (and delete-selection-mode (use-region-p))
      (delete-region (region-beginning) (region-end)))
    (insert-for-yank text)
    (if (consp arg)
        (goto-char (prog1 (mark t)
                     (set-marker (mark-marker) (point) (current-buffer)))))))
```

# Isearch

You can use these commands to pick an element from isearch history and drop back
into search:

```elisp
(defun isearch--switch-direction-on-fail+ ()
  (when (isearch-fail-pos)
    (isearch-repeat-backward)))

(define-key isearch-mode-map (kbd "C-c r") 'isearch-history-from-isearch+)
(defun isearch-history-from-isearch+ ()
  (interactive)
  (with-isearch-suspended
   (let* ((history (if isearch-regexp
                       regexp-search-ring
                     search-ring))
          (selectrum-should-sort-p nil)
          (x (completing-read "Isearch History: " history)))
     (setq isearch-new-string x)
     (setq isearch-new-message x)))
  (isearch--switch-direction-on-fail+))

(global-set-key (kbd "C-c r") 'isearch-history+)
(defun isearch-history+ ()
  (interactive)
  (let* ((history (append (list (car search-ring)
                                (car regexp-search-ring))
                          (cdr search-ring)
                          (cdr regexp-search-ring)))
         (selectrum-should-sort-p nil)
         (x (completing-read "Isearch History: " history)))
    (isearch-forward (member x regexp-search-ring) t)
    (setq isearch-yank-flag t)
    (isearch-process-search-string
     x
     (mapconcat 'isearch-text-char-description x ""))
    (isearch--switch-direction-on-fail+)))
```

# Swiper-like Line Jumping

For those who want it, here is a command to jump to the beginning of a matching line.

```elisp
(defvar selectrum-swiper-history nil
  "Submission history for `selectrum-swiper'.")

(defun selectrum-swiper ()
  "Search for a matching line and jump to the beginning of its text.  Obeys narrowing."
  (interactive)
  (let ((current-line (line-number-at-pos (point) t))
        (selectrum-should-sort-p nil)
        (minimum-line-number (line-number-at-pos (point-min) t))
        (buffer-text-lines (split-string (buffer-string) "\n")))
    (push-mark (point) t)
    (forward-line
     (- (get-text-property
         0 'line-num
         (completing-read "Line matching: "
                          (cl-loop for txt in buffer-text-lines
                                   for num from minimum-line-number to (+ minimum-line-number
                                                                          (1- (length buffer-text-lines)))
                                   unless (string-empty-p txt) ; Just skip empty lines.
                                   collect (propertize  txt
                                                        'selectrum-candidate-display-prefix
                                                        (concat "L" (number-to-string num) ": ")
                                                        'line-num num))
                          nil t nil
                          'selectrum-swiper-history))
        current-line))
    (beginning-of-line-text 1)))

```
