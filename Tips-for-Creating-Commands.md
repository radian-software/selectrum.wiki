# Using Data Associated with a Candidate

Sometimes, one wishes to select a candidate from a list, but actually use data associated with the candidate instead of the literal candidate itself. For example, for the Swiper-like command, although we choose a candidate line based on the candidate's contents, we actually care about the line number associated with that candidate.

There potentially many ways to associate data with a candidate (beyond the candidate's actual contents), but here are two:
1. Add text properties to the candidate.
   
   One way to use this approach is to add properties using the function `propertize`, and then retrieve that property from the selected candidate using `get-text-property`. One shortcoming to this approach is that `completing-read` tends to remove text properties when completing. `selectrum-read` does not have that limitation, but by using it, your command is no longer compatible with other completion frameworks, such as Icomplete.

   This situation might improve in the future in Emacs 28, using the new [`minibuffer-allow-text-properties`](https://git.savannah.gnu.org/cgit/emacs.git/commit/?id=14486c44885ffe4532118676aaa6e3783a0417bb).

   ```elisp
   ;; Add the property, such as with `mapcar'.
   (propertize "some candidate"
               'my-property my-data)
   ;; ... Later, retrieve the property.
   (get-text-property 0 'my-property selected-candidate)
   ```

2. Use an [`alist`](https://www.gnu.org/software/emacs/manual/html_node/elisp/Association-Lists.html) of candidate-data pairs.

   An alist is a list of key-value pairs. When passed an alist, `completing-read` will automatically use the first item in the list as the candidate. Once a candidate is selected, you can get its associated data from the alist using the functions `assoc` (which gets the first pair for a given key) and `cdr` (to get the value of the association). 

    When comparing string keys, remember to use one of
    - `equal`, which `assoc` does by default 
    - `string-equal`, which is equivalent to `equal`, but raises an error when arguments aren't strings or symbols
    - `equal-including-properties`, which considers text properties, unlike `equal` and `string-equal`.

    When using this approach, keep in mind that your candidates' contents must be unique, as text properties tend to be stripped and `assoc` will only return the first matching key-value pair.

    ```elisp
    (let* ((my-pairs ...)
           (chosen-candidate "Choose: " my-pairs)
           (associated-data (cdr (assoc chosen-candidate my-pairs))))
      ...)
    ```