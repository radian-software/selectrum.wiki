# Using Associated Data Instead of the Candidate Itself

Sometimes, one wishes to select a candidate from a list, but actually use data associated with the candidate instead of the candidate itself. 

For example, consider the [Swiper-like command](https://github.com/raxod502/selectrum/wiki/Useful-Commands#swiper-like-jumping-to-matching-lines) in which a user searches for a matching line. Although users choose a candidate line based on the candidate's text, the command actually needs the candidate's line number, not the text of said line, in order to jump to the right place.

There are potentially many ways to associate data with a candidate, but here are a few:

1. Add text properties to the candidate.
   
   One way to use this approach is to add properties using the function `propertize`, and then retrieve that property from the selected candidate using `get-text-property`. One shortcoming to this approach is that `completing-read` tends to remove text properties when completing. `selectrum-read` does not have that limitation, but by using it, your command is no longer compatible with other completion frameworks, such as [Icomplete](https://www.gnu.org/software/emacs/manual/html_node/emacs/Icomplete.html).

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
    - `equal`, which `assoc` uses by default 
    - `string-equal`, which is equivalent to `equal`, but raises an error when arguments aren't strings or symbols
    - `equal-including-properties`, which also considers text properties, unlike `equal` and `string-equal`.

    When using this approach, keep in mind that your candidates' contents must be unique, as text properties tend to be stripped and `assoc` will only return the first matching key-value pair.

    ```elisp
    (let* ((my-pairs ...)
           (chosen-candidate "Choose: " my-pairs)
           (associated-data (cdr (assoc chosen-candidate my-pairs))))
      ...)
    ```
3. Format the candidate to include the extra information.

   In the case of jumping to matching lines, this might mean prepending the line number to the front of the candidate, such as in  `("Line 1: This is my first line of text." "Line 2: This is the second line.")`. The data could then be extracted using the function `substring` and parsing functions like `string-to-number`. 

   Although simple, this approach does have its downsides. For example, in the Swiper-like command, if each candidate includes a line number, then it becomes harder to search for numbers that are actually in the buffer. Since any part of the candidate can be matched against, this can result in many false positives.