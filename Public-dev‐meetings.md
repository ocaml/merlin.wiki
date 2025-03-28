# Next meeting: to be announced (most likely in September)


# Previous meetings' notes

## 28/03/2025
### Present
-[x] Pixie Dust
-[x] Gerard Vemeulen
-[x] Jack Joergensen
-[x] Jean-Marc Eber
-[x] Arthur Wendling
-[x] Xavier Van de Woestyne
-[x] Nicolas Ojeda Bar
-[x] Ulysee Gerard
-[x] Joy Odinaka


### Agenda
- Introduction / Tour de table
- Xavier talks about the brand new Emacs mode `ocaml-eglot` that interfaces with OCaml-LSP server
- Questions
- Issues/PR dicussions

### Introduction
- Pixie, Xavier, Ulysse, Arthur work at Tarides
- Gerard is retired and is learning OCaml
- Jean-Marc is the CEO and Founder of LexiFi and is interested in OCaml tooling
- Nicolas works at LexiFi
- Joy Odinaka loves writing OCaml and is interested in editor tooling.

### Presentation by Xavier
- 2013 Fred and Thomas release Merlin, one of the first "language server", with support for acme, emacs and vim.
- lsp arrived with vscode and became a standard
- our goal is to use lsp in emacs too.
- lsp is very nice but tied to languages that looks like typescript 
- we added a lot of custom requests to provide the usual ocaml-centic features
- it became hard to maintain the legacy Merlin mode.
- Ocaml-eglot is available at https://github.com/tarides/ocaml-eglot and also on MELPA
- Every command is prefixed with `ocaml-eglot`. For example `ocaml-eglot-construct`

- Xavier presents how to install the mode and configure it.
- N: is it possible to use ocp indent for formatting ? X: yes, but you need a mode like reformater from steve purcell. But formatting is part of the LSP protocol and the server uses ocamlformat so you cannot use eglot format for that.

- There is a new major mode to replace tuareg: Neocaml

### Questions
- JME: thank you for the presentation. Is there currently one argument that would argue for staying with Merlin instead of migrating. X: I think Merlin is still a bit better for errors management and diplay, we will work on that. THere a two important reason to migrate: eglot is maintained by Emacs maintainers, it's probably faster and more efficient. 2nd we might stop add features to the vanilla merlin. The final goal is to deprecated merlin.el at some point. (snif)

- G: should I use Tuareg ? X: yes it is the better working major mode for now.

- Nojb: why do we stick with separate modes for syntax highlighting like tuareg. Why not only ocaml-eglot ? X: I think in a perfect roadmap we want to support more different workflows instead of fixing one. Tree sitter is the current trend to abstract syntac highlighting form the syntax tree. The goal is to have mode that plays well with other because it is complicated to make a choice.

- Nojb: difference between caml-mode and tuareg-mode X: I prefer caml-mode which has less features than Tuareg but they all work.

- G: what does the opam-switch-mode ? X: it allows switching from emacs

- They are going to test ocaml-eglot, especially since a recent big patch made things slower.
- Jean-Marc: Is there currently an argument that will argue for staying with Merlin instead of migrating to ocaml-eglot?
- X: For some features like for eaample error recovery and displaying merlin is more accurate that ocaml-eglot but this will change soon. ocaml-eglot is faster and more performant and merlin may not receive new updates in the long run. 
- X: Currently there's no dedicated maintener for merlin it's better to move to ocaml-eglot
- X: We have an intern that will start working on the draft of refactoring and this will be integrated in vscode and emacs and subsequently neovim.
- Gerard: Found a bug in tuareg. Where do I report it?
- X: There's a repository for tuareg and it has a dedicated maintener. 
- Nicolas: What is left of ocaml-mode or tuareg-mode that is still useful?
- X: It's a complex question since the main goal of ocaml-lsp is not to deal with syntax highliting. We can think of one unique mode to deal with syntax highlighting like with rust. One of the nice features of emacs is how we can deal with alternatives.
- Nicolas: What is the difference between ocaml-mode and tuareg-mode? Most users are confused with this.
- X: Tuareg mode is huge with some specific features
- Gerard: I saw you were using opam switch modes. what does it do? Can you change an opam switch from within emacs?
- X: Yes exactly.
- X: Does anyone have some features they feel are missing?
- Gerard: Still new to OCaml
- X: We have a repository which is fully open source and we are always looking to recieve feedback. You can open issues and send contributions.
- Ulysse: Switching to ocaml-eglot will improve performance a lot.

- X: I encourage everyone to upgrade to the lastest emacs (30) with lot of improvements (the eglot mode was a bit green when merged).

## 25/07/2024

### Present

- [x] Ulysse (@voodoos)
- [x] Xavier (@xvw)
- [x] Pizzie (@PizieDust
- [x] Sonja (@pitag-ha)
- [x] Florian Angeletti (@octachron)
- [x] Nicolas Ojeda Bär (@nojb)
- [x] Edwin Ansari (@edwinans)
- [x] Kento Okura (@kentookura)
- [x] Lucas Menou
- [x] Manas Jayanth (@ManasJayanth)
- [x] Guillaume Huysmans

### Agenda

- Introduction / Tour de table
- Florian talks about structured compiler output
- Nojb presents typed-grep
- Issues/PR dicussion

### Notes

#### Introduction / Tour de table

- Ulysse, Sonja, Xavier, Pizie, Tarides, editors team
- Florian, Inria Paris, works mostly on the compiler (typer and error messages)
- Edwin, Lexifi, software engineer doing OCaml
- Kento contributor to a math-oriented language implemented in OCaml ([Forester](https://github.com/jonsterling/ocaml-forester)) they are interested in adding editor support
- Nicolas, Lexifi, contributes to various parts of the ecosystem
- Lucas: newcomer in the ecosystem, curious
- Manas, worked on esy, interested in dev tools


#### Florian presentation [RFC](https://github.com/ocaml/RFCs/pull/45)
- Goal: output structured compiler diagnostics that other tools can read
- Example: F(X)(Y)(Z) the error is on the whole expr, should be on Z. The compiler uses colors for that ! This does not translate to lsp message
- Text format is not the right way to communicate this kind of information
- A multi-year effort for the compiler to output a structured format
- First effort in JSON done by an intern: it was a bit too centered on the JSON format and concerns about evolution
- Florian has a solution he likes quite a lot, he emits structured formatting information in sexp or json
- For more information there is a rfc: [Structured diangostics for the compiler](https://github.com/ocaml/RFCs/pull/45)
- Will be part of a future release (not 5.3). Subtyping rules are used for minor updates.

Q: Your format is a symbolic repr. of a sequence of actions in format. You then need to interpret it ?

A: You can call the existing interpreters in Syntax_doc or do simple things tailored for your use case

Q: Is it only for errors ?

A: It is for everything outputted by the compiler

Q: What about tools called by the compiler that output to stdout

A: We should redirect these to a file

Q: Availability as a library

A: Will be in compiler-libs (and later in an independent library)

Q: What about a "more simpler output" instead of a format-based one

A: Open to discussion ;)

Q: How many more tools do you plan to add to support users adapt to this new format?

A: compiler only need a serializer. No plans to ship a deserializer.

Q) Is there some notion of unique ID's for the errors

A) No, we only have a list of error messages and not a tree.

Q) Is it planned for 5.3?

A) No, after. There is a worry about PR review time at the moment.


#### Nicolas presentation

- A grep tool they use at lexify `grep_svn`that is able to grep into the cmt files (and iterates on the Typedtree)
- Semantic search of OCaml values, can find values/expressions of a particular type

Examples:
- `grep_svn -cmt 'List.filter'`
- `grep_svn -cmt '(__ (__ : floatarray): float array)'` 
- `grep_svn -cmt  'List.rev __ @ __'`
- `grep_svn -cmt 'match __ with None -> __ | Some __1 -> Some __1'`
- `grep_svn -cmt 'List.fold_left __ __ (List.map __ __)'`
- `grep_svn -cmt 'Stdlib.max (__:float) __'`

Q) Can flags be added to restrict the search size to a particular directory or list of files?

A) The possibilities are endless, can be easily modified for new functionality.

Q) Can we use this tool (is it opensource)?

A) Not at the moment, mostly used at LexiFi and quite specific. Probably open-sourcable. But would also be fairly simple to re-implement.

Q) Does the tool reconstructs the path of identifiers?

A) No it doesn't. Does a path comparison.

Q) While working on the compiler, there is a lot of instances of longident comparisons. Could grep_svn fine these instances?

A) Yes, probably

Q) Is it only a grep-like? What about sed? Can it be used to edit the code/rewrite?

A) Not implemented "yet". Should be possible to extend grep_svn with rewriting capabilities.

#### Issues/PR dicussion
We reached the end of the meeting slot at the end, so we did not tackle the last agenta item.

## 27/07/2024

### Attendees

- Ulysse (@voodoos)
- Xavier (@xvw)
- Pizzie (@PizieDust)
- Sonja (@pitag-ha)
- Florian Angeletti (@octachron)
- Darius Foo (@dariusf)
- Andrey Popp (@andreypopp)
- Nicolas Ojeda Bär (@nojb).

### Agenda

- Introduction / Tour de table
- Ongoing projects
- project-wide occurrences demo
- Issues/PR dicussion

### Notes

#### Introduction / Tour de table

- Ulysse: Lead maintainer on Merlin, contributes to OCaml LSP
- Pizzie: Formerly intern in editor's team, now also a contributor
- Sonja: Used to work on other OCaml tools, mostly `ppxlib`, has also worked on Merlin in the past, now does less technical work
- Xavier: Has joined Tarides this year and is working on Merlin and OCaml LSP
- Florian: Works on the compiler, particularly improving the error messages, also on tooling and integration
- Andrey: Used to work on esy, has also worked on OCaml LSP. Thinks OCaml editor support is very good and is looking forward to contributing to some of the features.
- Darius: PhD student in Singapore, generally interested in what's going on in the OCaml editors development. "It's in a very good state, much better state than a couple of years ago". Also seeing how to contribute.
- Nicolas: Works at Lexify, where they are heavy users of OCaml, so they're interested in everything in OCaml.

#### Ongoing projects

##### LSP for text based editors
- LSP is mostly primarily targeted on visual editors, but could also be very nice for text-based editors thanks to asynchronously and nice features. 
- However some UX work is required for this experience to be similar as the classic Merlin plugins, parts of the Merlin server API is more suitable for text-based editor's atm. 
- We want to enhance OCaml LSP to bridge that gap and eventually have extensions for the LSP plug-ins for Emacs and Vim, so that everyone can benefit from LSP.

##### Project-wide occurrences
- Demo and presentation 
 -  Including the details that are still missing to implement a project-wide renaming feature.
 - We really encourage people to start using it! - `dune build @build-index -w`

More info can be found in the [announce](https://discuss.ocaml.org/t/ann-project-wide-occurrences-in-merlin-and-lsp/14847) and [wiki](https://github.com/ocaml/merlin/wiki/Get-project%E2%80%90wide-occurrences).

Q&A summary:

Q: What's the performance of building the index? Why does it not form part of the default build target?

A: We don't have extensive benchmarks. In the projects where we've benchmarked, there's no major performance issue. What makes it resource heavy: For every change, you don't only need to rebuild the unit's index, but also all its transitive dependency indexes. Planned: On running the `occurrences` query, Merlin could ask dune to rebuild.

Q: Big codebases: Dune takes about 20-30 secs to build, our monorepo about 5 min.

A: We are very interested on usability feedback for very large codebases!


Q: Does the shape result keep type information?

A: No

Q: What's the state of project-wide occurrences in Emacs?

A: The Merlin plug-ins have very basic support right now. `merlin-project-occurrences` in emacs and `:MerlinOccurrencesProjectWide` in vim.

#### PRs and issues discussion

What kind of features are people interested in?

Florian: Suggestion for next meeting: focus on structured compiler diagnostics
```
{
  "metadata" :
    { "version" : [1, 0], "valid" : "Invalid", "invalid_paths" : [[]]},
  "compiler_log" :
    {
      "error" :
        {
          "kind" : "Report_error",
          "main" :
            {
              "msg" :
                [["Open_box", ["V", 0]], ["Open_box", ["B", 0]],
                  ["Text", "This expression has type"],
                  ["Simple_break", [1, 2]], ["Open_tag", "Inline_code"],
                  ["Open_box", ["B", 0]], ["Text", "float"], "Close_box",
```

Sonja: Which part of the editor stack are Andrey and Darius intersted in contributing?

-  Andrey: At Ahrefs, we have both backend and frontend in OCaml, some of the code is shared between the two, Melange builds frontend, OCaml builds backend. We'd love the editor tooling to understand which modality we're in. We've already done some work on dune's configuration on this. We've currently built an OCaml extension. Works very nicely with the whole Merlin stack. However, there are a few concrete feature use cases that fail. So I'd like to understand Merlin better to understand what's failing.

- Darius: I'm interested in improving the interactions between editor support and toplevel. Also interested in the interaction with the debugger.

Ulysse: What do you think about these meetings?

- Xavier: Very useful. Learned a lot about project-wide occurrences.

- Florian: Yes, very nice, I'd like to see more of them. ( :heart: )
