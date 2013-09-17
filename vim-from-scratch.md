# Dummies guide to setup merlin with vim.

This document is a work in progress, any feedback or addition is welcomed.

## Minimal vim setup

(TODO)

- filetype
- plugin on

## Adding merlin to the mix

Note that we encourage everyone to install merlin through opam, for two reasons :

1. it's a lot easier
2. you should then have a version of merlin that is known to work

That being said, it might make sense to install it from git :

- you want to help improve it (you're very welcome!)
- you noticed a bug in the opam version which is fixed on git
- you're cool and no one tells you what to do

With that in mind, feel free to choose the option you prefer.

### With opam

Just run (should work on 4.00.1 and 4.01.0):

    opam install merlin

And add the following to your .vimrc :

    let s:ocamlmerlin=substitute(system('opam config var share'),'\n$','','''') .  "/ocamlmerlin"
    execute "set rtp+=".s:ocamlmerlin."/vim"
    execute "set rtp+=".s:ocamlmerlin."/vimbufsync"

That not only adds merlin to your runtime path, but will always pick the version
corresponding to your opam switch without you needing to modify your config
(assuming you install merlin on each of your switches).

Thanks to Gabriel Kerneis for this contribution.

### From git

Once you have cloned you must run the following commands :

    # You can run the following with -help to have more informations
    ./configure
    make
    make install

The configure step will have printed you where the vim mode is installed. If it
is in `/some/path/ocamlmerlin/vim/` then you need to add :

    set rtp+=/some/path/ocamlmerlin/vim
    set rtp+=/some/path/ocamlmerlin/vimbufsync

To your .vimrc.  
You can the generate the documentation using :

    :helptags /some/path/ocamlmerlin/vim/doc

Note: although you can use pathogen here, we strongly recommand **not** using
Vundle. The reason for that being that you need to keep your vim plugin
synchronized with the ocamlmerlin executable (they need to understand the same
protocol), which probably won't be the case if you fetch the plugin from github.

## Discovering the shinny features

Follows a non-ordered list of the features merlin provides, and an explaination
on how to access them from vim.

### Error reporting

Merlin knows about the syntax and type errors of your code. And it can tell vim
about it.

We recommand using [Syntastic](https://github.com/scrooloose/syntastic) for
displaying these errors.

Once you have it, syntastic should ask merlin for errors in your buffer every
time you save your file. So little signs should appear on the border of your
window when you save and your code contains errors and disappear once you've
fixed them.

### Completion

Merlin offers completion as you would find it in other IDEs : given a prefix, it
will suggest all the elements of the current environment matching the given
prefix and display their type.

![completion in vim](vim_complete.png)

Completion should be available out of the box using the omnicompletion facility
of vim, you need only type `<C-x><C-o>` and a popup like the one in the previous
screenshot should appear.

Several plugins exists out there to make completion nicer to use in vim, they
should all work with merlin ; at the cost of a small configuration.

More information about such plugins is available in the documentation shipped
with merlin's vim plugin (so : `:h merlin.txt` or directly from
[github](https://github.com/def-lkb/merlin/blob/master/vim/merlin/doc/merlin.txt)).

### Extracting type informations

While coding, you can query Merlin for the type of expressions. You just need
to place your cursor on the expression you want type, and call `:TypeOf` (which
is bound by default en `<Localleader>t`) and vim should then display the type in
the command line, and highlight the considered expression.

For example :

![:TypeOf](vim_type_of.png)

Notice here that the cursor is on `map`, if it were on `Option` then the
signature of the `Option` module would have been printed.

Note also that you can *grow* (or shrink!) the expression you want to type, for
example on my previous code :

![:GrowEnclosing](vim_grow.png)

And you can do that several times (until there's nowhere letf to grow).

The TypeOf command also works in visual mode :

![visual selection](vim_visual.png)

![visual :TypeOf](vim_visual_type.png)

And accepts arguments! So `:TypeOf 23 + 42` would have given the same result as
on the last screenshot.

### Source browsing

There are mainly two ways Merlin can help you browse the source of you project.
One, which one can find in nearly every IDE on the planet, is a *jump to
definition* facility, accessible through the `:Locate` command.
That command is to be used in the same way as `:TypeOf` : either you give it an
argument (an arbitatry identifier, but no expressions, for obvious reasons) or
you place it on a word of your buffer and call it without arguments.

Note that it might happen that merlin fails to find the definition location of
the identifier you gave him, several things might explain that :

1. you are asking him for the definition of something defined in an other file
   and :
   - either that file is not in the load path of merlin (you need to setup a
     .merlin!)
   - or you didn't compile with -bin-annot.
2. you are asking him for the definition of something local to your file but the
   place where that thing is defined doesn't parse or doesn't typecheck, and the
   identifier is not present in the environment

If it doesn't work, but none of the above explains why, open an issue!

The other way of browsing your project is through the commands `:ML` and `:MLI`
which expect a module name as an argument (completion is provided!) and open the
corresponding file.

## Getting further

(TODO) `:Reload`, findlib packages, syntax extensions, .merlin

## Troubleshooting

(TODO) MERLIN\_LOG, -debug flag, creating issues
