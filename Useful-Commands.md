**When creating commands based on Selectrum, try to think about whether they actually need to use `selectrum-read` specifically. Can you make them work using just `completing-read`? If so, your commands will be useful to everybody, not just Selectrum users!**

# Kill Ring

## my-yank-pop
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

## yank-pop+
This command also provides completion, but otherwise acts as close to the original `yank-pop` as possible.

```el
(defun yank-pop+ (&optional arg)
 "Call `yank-pop' with ARG when appropriate, or offer completion."
 (interactive "*P")
 (if arg (yank-pop arg)
   (let* ((old-last-command last-command)
          (selectrum-should-sort-p nil)
          (enable-recursive-minibuffers t)
          (text (completing-read
                 "Yank: "
                 (cl-remove-duplicates
                  kill-ring :test #'string= :from-end t)
                 nil t nil nil))
          ;; Find `text' in `kill-ring'.
          (pos (cl-position text kill-ring :test #'string=))
          ;; Translate relative to `kill-ring-yank-pointer'.
          (n (+ pos (length kill-ring-yank-pointer))))
     (unless (string= text (current-kill n t))
       (error "Could not setup for `current-kill'"))
     ;; Restore `last-command' over Selectrum commands.
     (setq last-command old-last-command)
     ;; Delegate to `yank-pop' if appropriate or just insert.
     (if (eq last-command 'yank)
         (yank-pop n) (insert-for-yank text)))))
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

# Jumping to Lines
## Swiper-like Jumping to Matching Lines

For those who want it, here is a command to jump to the beginning of a matching line.

```elisp
(defvar selectrum-swiper-history nil "Submission history for `selectrum-swiper'.")
(defun selectrum-swiper ()
  "Search for a matching line and jump to the beginning of its text.  Obeys narrowing."
  (interactive)
  (let* ((selectrum-should-sort-p nil)
         ;; Check if can use the prefixing text property for better formatting.
         ;; It's slightly more convenient when going back through history.
         ;; Otherwise, target line number is just included in front of the line text,
         ;; but gets included in submission history.
         (using-selectrum (bound-and-true-p selectrum-mode))
         ;; Get accessible buffer content.
         (line-choices (cl-loop
                        with minimum-line-number = (line-number-at-pos (point-min) t)
                        with buffer-text-lines = (split-string (buffer-string) "\n")
                        with number-format = (format "L%%0%dd: " (length (number-to-string (length buffer-text-lines))))
                        for txt in buffer-text-lines
                        for num from minimum-line-number to (+ minimum-line-number
                                                               (1- (length buffer-text-lines)))
                        unless (string-empty-p txt) ; Just skip empty lines.
                        collect (if using-selectrum
                                    (propertize  txt
                                                 'selectrum-candidate-display-prefix
                                                 (format number-format num)
                                                 'line-num num)
                                  (concat (format number-format num) txt))))
        ;; Get the matching line.
        (chosen-line (completing-read "Jump to matching line: " line-choices
                                      nil t nil 'selectrum-swiper-history))
        ;; Get the corresponding line number.
        (chosen-line-number (if using-selectrum
                                (get-text-property 0 'line-num chosen-line)
                              (string-to-number
                               (substring (seq-take-while (lambda (char)
                                                            (not (char-equal ?: char)))
                                                          chosen-line)
                                          1))))
        ;; Get the current line number for determining the travel distance.
        (current-line-number (line-number-at-pos (point) t)))

    (push-mark (point) t)
    (forward-line (- chosen-line-number current-line-number))
    (beginning-of-line-text 1)))
```

## Jumping to Outline Headings

Except for formatting the headings, this command is very similar to the above `selectrum-swiper`. It is functionally similar to `counsel-outline`.

```elisp
(defvar selectrum-outline-history nil "History of chosen headings for `selectrum-outline'.")
(defun selectrum-outline ()
  "Jump to a heading.  Regexps are pre-defined.  Obeys narrowing."
  (interactive)
  (let ((selectrum-should-sort-p) ; Headings should stay in order of appearance.
        (using-selectrum (bound-and-true-p selectrum-mode)))
    ;; Just use Org's built-in features when applicable.
    (if (eq major-mode 'org-mode)
        (let ((org-outline-path-complete-in-steps)
              (org-goto-interface 'outline-path-completion))
          (org-goto))

      ;; Otherwise, have to find and format headings manually.
      (let* ((heading-regexp
              (cl-case major-mode
                ;; Groups: (1) level determinant, (2) heading text.
                ;; The top level is 0, for a zero-length determinant.
                (emacs-lisp-mode "^;;;\\(?1:;*\\)[[:blank:]]*\\(?2:[[:alnum:]][^z-a]*\\)\\'")
                (python-mode "^##\\(?1:\\**\\|#*\\)[[:blank:]]*\\(?2:[[:alnum:]][^z-a]*\\)\\'")
                (t (user-error "No headings defined for mode: %s" major-mode))))

             ;; Get the basic information of each heading in the accessible portion of the buffer.
             (buffer-contents (split-string (buffer-string) "\n"))
             (headings
              (cl-loop for txt in buffer-contents
                       for num from 1 to (1- (length buffer-contents))
                       ;; Only get the heading lines.
                       when (string-match heading-regexp txt)
                       ;; Heading text, Outline level, Line number
                       collect (list (match-string-no-properties 2 txt)
                                     (length (match-string-no-properties 1 txt))
                                     num)))

             ;; Create the prefix headings ("H1", "H1/h2", etc.)
             (formatted-headings
              (cl-loop
               ;; Variables for keeping track of heading "path".
               with prefix-list = '()   ; List of parent headings.
               with prev-heading-level = 0
               with prev-heading-text = nil
               ;; Techinically, heading titles can be repeated, so we include line numbers for context.
               with number-format = (format "L%%0%dd: " (length (number-to-string (length buffer-contents))))
               for (heading-text heading-level line-num) in headings
               collect (progn
                         ;; Check if we've moved to a different level.
                         (when (/= heading-level prev-heading-level)
                           ;; Update the prefix-list appropriately.
                           (setq prefix-list (if (> heading-level prev-heading-level)
                                                 (append prefix-list (list prev-heading-text))
                                               (cl-subseq prefix-list 0 heading-level)))
                           ;; Update prev-heading-level to current.
                           (setq prev-heading-level heading-level))

                         ;; Always update the previous heading.
                         (setq prev-heading-text heading-text)

                         ;; While Selectrum doesn't do it, it seems properties are stripped away
                         ;; by default with `completing-read', so the most compatible method might
                         ;; be to just include the line number at the front of the string and then
                         ;; extract it as a target.  This should work with Icomplete.
                         ;;
                         ;; Please update if there's a better way.
                         (if using-selectrum
                             (propertize (concat (string-join prefix-list "/")
                                                 (and prefix-list "/")
                                                 heading-text)
                                         'selectrum-candidate-display-prefix
                                         (format number-format line-num)
                                         'line-num line-num)
                           (concat (format number-format line-num)
                                   (concat (string-join prefix-list "/")
                                           (and prefix-list "/") heading-text))))))

             ;; Get the desired heading.
             (chosen-heading (completing-read "Jump to heading: " formatted-headings
                                              nil t nil
                                              'selectrum-outline-history))
             ;; Get the line number for that heading.
             (chosen-line-number (if using-selectrum
                                     (get-text-property 0 'line-num chosen-heading)
                                   (string-to-number
                                    (substring (seq-take-while (lambda (char)
                                                                 (not (char-equal ?: char)))
                                                               chosen-heading)
                                               1))))
             ;; Get the current line number to determine the travel distance.
             (current-line-number (line-number-at-pos (point))))

        ;; Now do the actual movement, but first push mark.
        (push-mark (point) t)
        ;; Using `goto-line' isn't recommended for non-interactive use.
        (forward-line (- chosen-line-number current-line-number))
        (beginning-of-line-text 1)))))
```


# Switching buffers / files

## Switch to recent file
Simple function to list recent files using Selectrum. I bind to `C-x C-r`.

```el
(defun recentf-open-files+ ()
  "Use `completing-read' to open a recent file."
  (interactive)
  (let ((files (mapcar 'abbreviate-file-name recentf-list)))
    (find-file (completing-read "Find recent file: " files nil t))))
```

## Switch to buffer or recent file
Switch to open buffer or recent file. Narrow to hidden buffer with `" "` prefix, to files with `"f "` prefix and to buffers with `"b "` prefix. (See https://github.com/raxod502/selectrum/issues/9#issuecomment-631325725)

```elisp
(defun selectrum-switch-buffer+ ()
  (interactive)
  (let* ((selectrum-should-sort-p nil)
         (candidates                  
          (let* ((cb (window-buffer
                      (minibuffer-selected-window)))
                 (bf (or (buffer-file-name cb) "")))
            (lambda (input)
              (let* ((buffers (mapcar #'buffer-name
                                      (cl-delete-if
                                       (lambda (buf)
                                         (eq buf cb))
                                       (buffer-list))))
                     (files (cl-delete-if (lambda (f) (string= f bf))
                                          (copy-sequence recentf-list)))
                     (candidates ()))
                (cond ((string-prefix-p " " input)
                       (setq input (substring input 1))
                       (setq candidates
                             (cl-delete-if-not
                              (lambda (name)
                                (string-prefix-p " " name))
                              buffers)))
                      ((string-prefix-p "b " input)
                       (setq input (substring input 2))
                       (setq candidates
                             (cl-delete-if
                              (lambda (name)
                                (string-prefix-p " " name))
                              buffers)))
                      ((string-prefix-p "f " input)
                       (setq input (substring input 2))
                       (setq candidates files))
                      (t
                       (setq candidates
                             (append
                              (cl-delete-if
                               (lambda (name)
                                 (string-prefix-p " " name))
                               buffers)
                              files))))
                `((candidates . ,candidates)
                  (input . ,input))))))
         (cand (selectrum-read "Switch to: " candidates)))
    (cond ((member cand recentf-list)
           (find-file cand))
          (t
           (switch-to-buffer cand)))))
```

# Info
## Jumping to an Info Node
The command `selectrum-info` has you select a top-level node, like `"emacs"` or `"elisp"`, and then select a sub-level node. You can also just pass in a top-level node as an argument, like in the example commands `selectrum-info-emacs-manual` or `selectrum-info-elisp-manual`. This is based on the work of the user `Luis-Henriquez-Perez`, [who wrote a similar feature for Counsel](https://github.com/abo-abo/swiper/pull/2310).

```elisp
(defun selectrum--info-get-child-node (top-node)
  "Create and select from a list of Info nodes found in the parent node."
  (save-selected-window
    (completing-read
     "Info Sub-Topic: "
     (with-temp-buffer
       ;; Some nodes created from multiple files.
       (info top-node (current-buffer))
       (cl-loop
        for line in (split-string (buffer-string) "\n")
        when (string-match (rx "* "
                               (group (1+ (or alnum blank)))
                               "::"
                               ;; Include the description, if one exists.
                               (optional
                                (0+ blank)
                                (group (1+ (or alnum blank)))))
                           line)
        ;; This approach cuts off some descriptions that aren't one one line.
        ;; That should be okay, but some complete lines will have "..."
        ;; at the end.
        collect (propertize (match-string 1 line)
                            'selectrum-candidate-display-suffix
                            ;; Include the description, if one exists.
                            (when-let ((desc (match-string 2 line)))
                              (propertize (concat " - " desc " ...")
                                          'face 'completions-annotations))))))))

(defun selectrum-info (&optional top-node)
    "Go to a node of an Info topic.  For example, you can go to \"(magit)Notes\"
by selecting \"magit\", then \"Notes\"."
  (interactive)

  ;; Initialize Info information so that the proper directories
  ;; can be found.
  (info-initialize)

  (save-match-data
    (let* (;; Get all Info files.
           (node-files
            (cl-loop for directory in (or Info-directory-list
                                          Info-default-directory-list)
                     ;; If the directory exists
                     when (file-directory-p directory)
                     ;; get all files with ".info" in their name.
                     append (directory-files directory nil "\\.info" t)))

           ;; Get the names of the Info nodes, based on the file names.
           (node-names (cl-remove-duplicates
                        (cl-loop for file in node-files
                                 do (string-match "\\(.+?\\)\\." file)
                                 collect (match-string 1 file))
                        :test #'equal))

           ;; Select a top node/topic.
           (chosen-top-node (cond
                             ((null top-node)
                              (completing-read "Info Topic: " node-names nil t))
                             ((member top-node node-names)
                              top-node)
                             (t (error "Top-level Info node does not exist: %s"
                                       top-node))))

           ;; Select a child node.
           (chosen-child-node (selectrum--info-get-child-node chosen-top-node)))

      ;; Go to the chosen child node.
      (Info-goto-node (format "(%s)%s" chosen-top-node chosen-child-node)))))

(defun selectrum-info-emacs-manual ()
  "Like `selectrum-info', but directly choose nodes from the Emacs manual."
  (interactive)
  (selectrum-info "emacs"))

(defun selectrum-info-elisp-manual ()
  "Like `selectrum-info', but directly choose nodes from the Emacs Lisp (Elisp) manual."
  (interactive)
  (selectrum-info "elisp"))
```


