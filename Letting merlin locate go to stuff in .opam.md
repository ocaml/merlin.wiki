To use merlin-locate to go to the source of things installed with opam, you first of all need to keep the source around when installing, and let opam create .cmt files:

    export OPAMKEEPBUILDDIR=true
    export OCAMLPARAM="_,bin-annot=1"

(You might want to put those lines in your ~/.bashrc if you always want this to go for all your opam stuff.) Then install your package, or reinstall if you already installed without these variables set. So if you already installed batteries without bin-annot/KEEPBUILDDIR, you can do

    opam reinstall batteries

Now if you do `find ~/.opam -name '*.cmt'` you should see a bunch of .cmt files, for any package you want  "locate" to go to, you'll need to put it into your .merlin using both S and B. If you want everything in your .merlin, you can do e.g.

    find ~/.opam -name '*.cmt' -print0|xargs -0 -I{} dirname '{}'|sort -u|sed 's/.*/S &\nB &/' >> .merlin

Now you should be able to use merlin-locate on symbols like `Hashtbl.enum` and go straight to the definition.