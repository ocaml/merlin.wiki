There are two ways of installing merlin: through opam and manually. If
you do not wish to try the development version, it is recommanded to install merlin through opam.


Installing merlin and its emacs mode with opam
==============================================


Installing merlin
-----------------

To install merlin with opam just issue

    opam install merlin
    
It should download and install the last release of merlin. To check
that merlin is indeed installed (and that you have a well configured
opam) you can try to run `ocamlmerlin`.

Configuring emacs
-----------------

Add at the end of your emacs configuration file (for instance `~/.emacs.el`)

    (add-to-list 'load-path (concat (replace-regexp-in-string "\n$" "" (shell-command-to-string "opam config var prefix")) "/share/emacs/site-lisp"))
    (require 'merlin)

Then whenever you start emacs, merlin will be loaded. Try it by
issuing (in emacs) `M-x merlin-version` (`M-x` stands for `Alt+x`). It
should display the version of merlin you are using.

You can now skip the next section and play with merlin.

Installing merlin manually
==========================

You can also (if you're interested in the bleeding edge feature or want to contribute) install the version form source

Compilation
-----------

To compile and install merlin, the process is standard:

    git clone https://github.com/def-lkb/merlin.git
    cd merlin
    ./configure --prefix /usr/local
    make
    sudo make install

You can specify any path for the prefix, and merlin will install
itself in this directory (the default being `/usr/local`).

You can now run `ocamlmerlin` to check if the installation is
successful.

Configuring emacs
-----------------

The process is similar to the installation with opam, you have to append to your emacs configuration file (for instance `~/.emacs.el`):

    (add-to-list 'load-path "<PREFIX>/share/emacs/site-lisp")
    (require 'merlin)

where `<PREFIX>` is the prefix you specified to the configure script
of merlin in the previous step. You can now restart emacs and check if that worked by issuing `M-x merlin-version`.

Discovering the emacs mode
==========================

Enabling the mode
-----------------

To enable the mode, issue (in a ML buffer, merlin works only on implementations):

    M-x merlin-mode
    
If you wish to enable merlin whenever you open a ML buffer you can put
in your configuration file:

    (add-hook 'tuareg-mode-hook 'merlin-mode)

if you are using tuareg, or

    (add-hook 'caml-mode-hook 'merlin-mode)
    
if you are using the caml-mode.

Overview: synchronization
-------------------------

Merlin works by synchronizing your buffer with a toplevel, and
querying the toplevel to get the type of expressions or to provide
completion. Synchronization is done on saving the buffer or before
performing any query. The synchronization is done up to the phrase
containg the position of the cursor.

This feature gives you already a lot of powers as synchronizing
detects and reports errors. For instance, if you save your file and
there is an error before the cursor, then it will be reported by a `!`
in the margin and it will highlight the expression causing the
error. You can go there by pressing `C-c C-x` (`merlin-next-error`),
and it will display the error message.

Merlin reports warning too (with a `?`) but you can tell it to ignore
them by issuing:

    (setq merlin-report-warnings nil)
    
Finally, synchronization by default ignores errors in the current
phrase because it might not be complete yet. If you want to check also
for errors in the current phrase you can use `C-c C-RET`
(`merlin-to-point`).
