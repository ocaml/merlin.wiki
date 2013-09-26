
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

Synchronization due to merlin commands do not report errors and
warnings.

Completion
----------

The emacs mode provides two ways of completing expressions:

- `completion-at-point`: the native completion engine of emacs
- `auto-complete`: a fancier completion system

### Completion at point

Completion using `completion-at-point` should work out of the box. To
try it, for instance type `Array.ma` followed by `M-x
completion-at-point` (bound to `M-tab` in recent version of emacs), it
will display a completion buffer with the different candidates and
their types.

Moreover, `completion-at-point` will display the type of the ident you
are typing even if it is not a complete match (for instance a first
call after having typed `Array.map` will display the type of
`Array.map` and a second call will pop up the completion buffer).

### Auto-complete

To use merlin with auto-complete you will need to have installed
auto-complete. This guide does not cover the installation of
auto-complete (but a `M-x package-install<RET>auto-complete<RET>`
should do).

By default, if auto-complete is installed, merlin will only register a
source named `merlin-ac-source` and do nothing about it. If you issue:

    (setq merlin-use-auto-complete-mode t)
    
it will enable auto-complete in merlin buffers and add the merlin
source to the default sources. You can now use auto-complete as you
usually do.

On top of that merlin defines a binding `C-c <tab>`
(`merlin-try-complete`) that calls explicitly auto-complete.

Finally, during a completion you can run `C-c C-l` to go to the
definition of the selected candidate.

Getting the types of expressions
--------------------------------

To get the type of ident under the cursor, issue `C-c C-t`
(`merlin-type-enclosing`). It will highlight the ident and display its
type. You can then call `C-<up>` (and `C-<down>`) to climb the typed
tree and see type of bigger expressions surrounding the cursor.

If there is a region, it will instead display the type of the region.

Further calls to `C-c C-t` will improve the verbosity of the displayed
type, by expanding aliases.

`C-c t` (`merlin-type-expr`) allow you to enter expression and display
its type.

Navigation
----------

You can navigate between phrases using `C-c C-n`
(`merlin-phrase-next`) and `C-c C-p` (`merlin-phrase-prev`).

Locate
------

On an identifier you can type `C-c C-l` (`merlin-locate`) that will
jump to the definition (or binding location) of the identifier.

If the identifier is defined in another file, then you need compile
your code with `bin-annot` to provide merlin with the `.cmt`s

Other
-----

To refresh the `.cmi` cache of merlin (after a compilation for
instance), issue `C-c C-u` (`merlin-refresh`). If you want to restart
the merlin processus, issue `C-c r` (`merlin-restart-process`).

You can load a findlib package using `C-c l` (`merlin-use`).

Configuring your project
------------------------

Or " *why doesn't merlin know about my other files?* "

By default, when you edit a file in a directory `foo/` merlin will add `foo/` to
its load path. As your projects grow however, your files will often be spread
among several (sub)directories, at this point you will need to inform merlin
about the structure of your project.

To do that, you need to create a `.merlin` file at the root of your project.
A `.merlin` file will look something like :

    # structure of my awesome project
    S src
    S src/foo
    S src/bar

    B _build/src
    B _build/src/foo
    B _build/src/bar

The `S` directive tells merlin where to find source files and the `B`
tells it where to find cmi (used for basically everything) and cmt
(used for `merlin-locate`) files.

There is a lot more to `.merlin` files than just `S` and `B`. Have a look at
[the power guide to .merlin](dot-merlin-advanced) to know more.

