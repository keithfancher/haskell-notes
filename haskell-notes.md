# Learn Me a Haskell, Finally

**(or: Notes of a Haskell Beginner)**

Notes about things I keep forgetting, or continue to find confusing, while
learning Haskell.

This is not meant as a comprehensive guide, but rather is a scattered
collection of useful information and resources. These notes cover some
meta/toolchain stuff as well aspects of the language itself.

This is a living document -- I'll update it as my understanding of a concept
solidifies, or if something relevant changes.

(Note: I'm writing this selfishly. Primarily, *I* am the document's target
audience. Apologies if I make some assumptions throughout. Also, I'm new to
Haskell, so I'm probably wrong about everything. Sorry again!)


## Table of contents

* [Getting started](#getting-started)
* [Installation / Toolchain stuff](#installation--toolchain-stuff)
  * [Initial setup](#initial-setup)
  * [Testing it out](#testing-it-out)
  * ["Real" projects](#real-projects)
  * [Update, 2026: The stack and cabal situation](#update-2026-the-stack-and-cabal-situation)
  * [A special note about stack install](#a-special-note-about-stack-install)
  * [Stackage](#stackage)
  * [One big fat Stack caveat: HLS issues](#one-big-fat-stack-caveat-hls-issues)
     * [Symptoms of the problem](#symptoms-of-the-problem)
     * [Resolving / working around Stack+HLS issues](#resolving--working-around-stackhls-issues)
     * [Further reading about these issues](#further-reading-about-these-issues)
  * [Editor stuff](#editor-stuff)
     * [VS Code](#vs-code)
     * [Neovim](#neovim)
     * [Other editors](#other-editors)
  * [Static analysis](#static-analysis)
* [Pattern matching](#pattern-matching)
  * [Function argument pattern matching and case statements](#function-argument-pattern-matching-and-case-statements)
  * [Guards](#guards)
  * [Pattern matching vs guards](#pattern-matching-vs-guards)
  * [Pattern matching references](#pattern-matching-references)
* [Monad stuff](#monad-stuff)
  * [Some useful monads](#some-useful-monads)
  * [Monad transformers](#monad-transformers)
     * [Using monad transformers](#using-monad-transformers)
     * [Order of composition](#order-of-composition)
     * [Lifting](#lifting)
     * [Monad transformer libraries](#monad-transformer-libraries)
     * [mtl and transformer type classes](#mtl-and-transformer-type-classes)
     * [Monad transformer resources](#monad-transformer-resources)
* [Error handling](#error-handling)
  * [Exceptions](#exceptions)
  * [(Avoid) partial functions](#avoid-partial-functions)
  * [Stack traces?](#stack-traces)
* [Language extensions](#language-extensions)
* [Everyday programming tasks](#everyday-programming-tasks)
  * [CLI arguments](#cli-arguments)
     * [A special note on variable-length argument lists](#a-special-note-on-variable-length-argument-lists)
     * [Other libraries](#other-libraries)
  * [Unit testing](#unit-testing)
  * [JSON parsing](#json-parsing)
  * [Parsing in general](#parsing-in-general)
  * [Time and dates](#time-and-dates)
  * [HTTP requests](#http-requests)
  * [Working with text](#working-with-text)
  * [Debugging](#debugging)
  * [Concurrency](#concurrency)
* [Miscellaneous good reads](#miscellaneous-good-reads)
* [Document meta](#document-meta)


## Getting started

These notes won't be enough to get you started. If you're *brand* new, get
yourself a book:

* [Get Programming in
  Haskell](https://www.manning.com/books/get-programming-with-haskell) by Will
  Kurt. I thought this was fantastic. Great balance of theory and practice,
  fun examples, &c. The goal is to get you fluent enough to start building
  "weekend projects" in Haskell. (But also to understand what the hell you're
  doing.)
* [Programming in Haskell](https://www.cs.nott.ac.uk/~pszgmh/pih.html) by
  Graham Hutton. Just started working through this one. Drier, but a good
  complement to *Get Programming in Haskell*. Highly recommended by the
  Haskell community.
* [Haskell Programming from First Principles](https://haskellbook.com/). It's
  a damn encyclopedia, 1200 pages. I haven't read it yet.
* [Real World Haskell](http://book.realworldhaskell.org/). Free! But old.
  Could be valuable, but don't start here.
* [Learn You a Haskell](http://www.learnyouahaskell.com/). I love this book. A
  really amazing (and also free!) reference, though it too is a bit old these
  days. Still fantastic to read, but beware that certain info might be
  out-of-date.

Aside from books, this [CIS 194: Intro to
Haskell](https://www.seas.upenn.edu/~cis1940/fall16/) course is supposedly a
very good intro. And free!

There's also [Write Yourself a Scheme in 48
Hours](https://en.wikibooks.org/wiki/Write_Yourself_a_Scheme_in_48_Hours),
which aims to be an introduction to Haskell. However, the more I learn about
Haskell, the more I'd hesitate to recommend this tutorial to a beginner. Aside
from being extremely fast-paced in its explanations, its code also tends to be
quite ugly. (Not super well-factored, filled with confusing "magical"
one-liners, lots of partial functions and incomplete pattern-matches, etc.)

Still, it's an interesting tutorial nonetheless. And writing your own language
-- what a cool first project! (Or fifth project, or whatever.) It might be a
good exercise for an intermediate Haskeller to go through and clean up the
code themselves...


## Installation / Toolchain stuff

Toolchain stuff. A nightmare in any language. And the current state of any
language's ecosystem is the result of years of evolution, working to solve
problems that beginners like us have no context for.

Oh well! Whatever! Gotta start somewhere! Here's what's worked for me so far.
Easy to set up, easy to maintain.

### Initial setup

0. Don't install GHC with your system's package manager. If you already did,
   uninstall it. Fewer surprises down the road this way.
1. Install [GHCup](https://www.haskell.org/ghcup/).
2. Fire it up (`ghcup tui`) and use it to install GHC (the compiler), HLS
   (language server, used for IDE-like features in your editor), and
   (probably) Stack. (More on Stack later.) It will install cabal
   automatically, I believe. (More on cabal later too.)
3. If you're unsure about which versions to install, you can go by what GHCup
   marks as "recommended". (Note that you can still use different versions of
   GHC in your specific projects -- you're not "locked in" with this. It's
   also very easy to install/uninstall different versions with GHCup. AND you
   can have multiple versions installed simultaneously. So don't stress about
   this step.)
4. Put `~/.ghcup/bin` in your path, probably. (Or whatever the equivalent
   directory is on your system. I'm on Ubuntu.)

That's it for initial setup. You can keep everything updated easily with
GHCup, and everything it does/installs is centralized to `~/.ghcup` (or your
system's equivalent). If you screw it all up and want to start fresh, just
blow that directory away. No harm.

### Testing it out

Now you can, e.g., run `ghci` from your terminal and poke around. Or use `ghc`
to compile/interpret your one-off Haskell scripts. This is effectively your
"system" version of GHC (thought it's confined to your home dir, not actually
installed system-wide).

That alone is probably enough to get you most of the way through beginner
tutorials, and even most beginner books.

### "Real" projects

...but eventually you'll want to build real projects. Can o' worms.

There's this whole "Stack or cabal" thing. Also, Stack *uses* cabal. Also,
"Stack" refers to a couple of distinct ideas, sort of? And so does cabal? I
don't have full context. Again, here's what got me started.

Assuming you installed Stack as part of the steps above:

1. `stack new cool-project-name`. This creates a fresh directory from a
   default project template. Good enough for the likes of us, for now.
2. `cd cool-project-name`. Poke around.
3. `stack build`. This'll install dependencies, do initial setup if any is
   required, generate some project files, etc. Note that Stack will also
   install its own version of GHC for your project, depending on the config in
   your `stack.yaml` file. More on this later. These versions go in
   `~/.stack`, or your system's equivalent. (You don't have to worry about
   them, or do anything special to use them. Stack takes care of it.)
4. `stack exec cool-project-name-exe`. Run your code! (I personally popped
   into my `package.yaml` and got rid of that `-exe` extension because it
   looked weird to me, but YMMV.)

I'm not going to go too in-depth here. I highly recommend *Get Programming in
Haskell*, which uses Stack for all the projects in the latter half of the book
and provides some great insight throughout.

**NOTE:** Before you get too deep with Stack, you should be aware of [one very
important caveat related to the Haskell Language Server](#one-big-fat-stack-caveat-hls-issues).
This may ultimately influence your decision to go with Stack or Cabal as a
build system for your future projects. (That said, it shouldn't stop you with
playing around with Stack for now.)

**NOTE:** See ["Update, 2026"](#update-2026-the-stack-and-cabal-situation)
section below for some updated recommendations re: the stack and cabal
situation.

Some other useful stuff:

* [The Stack intro user guide](https://docs.haskellstack.org/en/stable/tutorial/)
* [stack.yaml versus package.yaml versus a Cabal
  file](https://docs.haskellstack.org/en/stable/topics/stack_yaml_vs_cabal_package_file/)
* Stack uses a tool called [hpack](https://github.com/sol/hpack) to generate
  cabal files. I had to poke around in hpack's docs to solve some early
  project problems. You might too.
* ["Why is stack not
  cabal?"](https://www.fpcomplete.com/blog/2015/06/why-is-stack-not-cabal/), a
  good article with some historical context for the whole stack/cabal
  situation.
* [A useful thread](https://discourse.haskell.org/t/stack-age-and-hls-workflow-s/15260/23)
  on the Haskell discourse that summarizes how to get the most from a
  Stack/ghcup/HLS setup. (TL;DR: Configure stack to install GHC via ghcup.
  This is now ghcup's default.)

### Update, 2026: The `stack` and `cabal` situation

**TL;DR:** As of now, I would still recommend `stack` to a beginner as the
best way to get started with Haskell projects. But **I would recommend moving
to `cabal` for "real" projects once you're comfortable with the ecosystem**.

After *years* of using (and recommending) Stack, I have consistently run into
a number Stack-specific issues that simply ruin the experience. I've
stubbornly stuck with Stack because *in theory* it's my perfect build tool.
But in practice, the downsides simply don't outweigh the upsides.

As I mentioned above: for "real" projects, I would recommend using `cabal`
(and `hpack`, which makes dealing with `.cabal` files way less tedious and
error-prone). With a combination of `cabal`, `hpack`, `ghcup`, and a decent
`Makefile`, you can pretty much get where you were with Stack, but *without*
the additional Stack-specific headaches. (You can even still use Stackage
snapshots, if you like!)

### A special note about `stack install`

Most tutorials I found suggest that you need to `stack install` your
dependencies. **This is false!** Adding a dependency to your `package.yaml`
file is *all* you need to do. Running `stack build` will do the rest. I don't
know why this rumor is so rampant.

The `stack install` command does only *one* thing: it copies binaries to your
local binary directory. That's it! Odds are you don't want to do that ever,
except for the occasional utility that you'll use *outside of the context of
your project*.

See [this excellent section of the Stack user
guide](https://docs.haskellstack.org/en/stable/tutorial/stack_build_synonyms/#the-stack-install-command-and-copy-bins-option)
for more information and clarity.

### Stackage

[Stackage](https://www.stackage.org/) seems like a great idea to me. "Stable
Haskell package sets", or "A distribution of compatible Haskell packages from
Hackage that build together". In short, you get a versioned set of the
most-used Haskell packages that are known to work well together, *and* with a
given version of GHC.

By default when you `stack new` a new project, it depends on the latest LTS
release of stackage. (You can change this by passing an arg to `stack new` or
changing the resolver in your `stack.yaml` file. But you probably don't need
to.)

There's an LTS for every major GHC version and plenty of minor versions. In
practice, this has worked great for me so far. The only minor downside is
that, typically, the stackage LTS won't be on the absolute latest version of
GHC. (Since the whole package set needs to be vetted/compatible with that
version.) If you care, you can use one of the nightly stackage releases to get
the latest/greatest. If it works for you, you're good to go.

(You can use packages that aren't in stackage too, of course. But I haven't
needed to yet. It's a solid foundation.)

### One big fat Stack caveat: HLS issues

I've wholeheartedly recommended Stack [above](#real-projects), and there's a
good reason: it's a fantastic tool. **HOWEVER,** there is one major caveat
which bears mentioning:

**You will run into occasional, annoying issues with the Haskell Language
Server when working on Stack projects. These issues do *not* occur with Cabal
projects.** This may influence your decision to go with Stack or Cabal as your
build tool of choice.

Specifically, you'll notice these issues when working in Stack projects with
multiple "components". For example, the default Stack projects contains
components for `lib` (aka `src`), `app`, and `test`.

(**Note:** If you're just getting started and don't want to get into the weeds
yet, feel free to [skip to the next section](#editor-stuff) of the doc!)

#### Symptoms of the problem

You will find at times that updates you've made in one component will *not* be
reflected in other components, according to HLS. (For example, if you've added
a field to a data type in `src`, HLS will *not* complain if that field is
still missing in source files within `app` and `test`.)

The compiler (and therefore `stack build`, etc.) will still detect and
complain about these changes. The issue is solely within your editor, due to
[various communication issues](https://github.com/commercialhaskell/stack/issues/6154)
between HLS and Stack which have yet to be resolved.

In other cases, you might spot mysterious errors at the top of some source
files (things like `failed to load packages, cannot satisfy -package
<main-lib>`, for example). These errors will prevent HLS from working in the
given file. Alternatively, you may simply notice HLS not working at all, but
without displaying any errors.

The root of all these issues is the same, and thankfully, the workarounds are
also all the same.

#### Resolving / working around Stack+HLS issues

Apologies for the wishy-washy nature of these instructions. It's not 100%
clear to me why *some* of these steps work only *some* of the time.

1. Run `stack build` and restart the language server. (There's a command to
   "Restart Language Server" in VS Code. In neovim, the command is
   `:LspRestart`.) You may or may not need to `stack clean`, or even `stack
   purge`, beforehand. Note that if your code is in a bad state, you **may
   need to fix compilation errors so it can successfully build** before the
   above will work. This is especially annoying to do without a working
   language server :(
2. If that doesn't work, try [clearing the HLS build
   cache](https://haskell-language-server.readthedocs.io/en/latest/troubleshooting.html#clearing-hls-s-build-cache),
   then repeating the above steps. (TL;DR: `rm -rf ~/.cache/hie-bios/`)
3. If *that* doesn't work, try the above steps, but additionally restart your
   editor as well, not just the language server.

You may find it easiest to just do all three steps right off the bat, as I do,
for the most consistent results. But note that the issue will occur again in
the future as your code changes, and you'll need to repeat the above steps.

**Bonus setup steps, which *might* help lessen these issues moving forward:**

1. Use a locally-compiled version of HLS, built with the same GHC version as
   your project. See [the HLS docs](https://haskell-language-server.readthedocs.io/en/latest/troubleshooting.html#static-binaries)
   for more details. GHCup makes this very easy! (e.g. `ghcup compile hls -v
   2.9.0.0 --ghc 9.6.5`)
2. Provide an explicit `hie.yaml` file in your project. To start with, this
   can be as simple as:
   ```yaml
   cradle:
     stack:
   ```
   Again, see [the HLS docs](https://haskell-language-server.readthedocs.io/en/latest/configuration.html#examples-of-explicit-hie-yaml-configurations)
   for more details. (Note that for at least one of my projects, this was not
   sufficient. See [the comments in my hie.yaml](https://github.com/keithfancher/tvmv/blob/master/hie.yaml)
   file for more details.)
3. Use Cabal instead of Stack. I personally prefer the UX of Stack, but, at
   least for now, the HLS integration with Cabal is tighter and these issues
   don't occur. If you'd like to try migrating an existing project from Stack
   to Cabal, there's [a handy tool](https://github.com/hasufell/stack2cabal)
   that makes it very straightforward.

#### Further reading about these issues

- [HLS troubleshooting page](https://haskell-language-server.readthedocs.io/en/latest/troubleshooting.html#problems-with-multi-component-support-using-stack):
  "Problems with multi component support using stack".
- [Stack github issue](https://github.com/commercialhaskell/stack/issues/6154): "Improve stack support for HLS".
- [HLS github issue](https://github.com/haskell/haskell-language-server/issues/366) for the same problem.
- Various other semi-related github issues: [HLS#735](https://github.com/haskell/haskell-language-server/issues/735), [HLS#3932](https://github.com/haskell/haskell-language-server/issues/3923), [HLS#3738](https://github.com/haskell/haskell-language-server/issues/3738).
- [A related Reddit thread](https://www.reddit.com/r/haskell/comments/yr09pb/hls_stack_bizarre_redherring_error_about_ghcide/): "HLS + Stack = bizarre red-herring error about ghcide versions".
- [A related discussion on the Haskell Discourse](https://discourse.haskell.org/t/stack-and-hls-questions-about-the-present-and-future/10275): "Stack and HLS, questions about the present and future".

### Editor stuff

Odds are you can use your favorite text editor and it'll work just fine! And
thanks to the magic of the [language server
protocol](https://microsoft.github.io/language-server-protocol/) generally, and the
[haskell-language-server](https://haskell-language-server.readthedocs.io/en/latest/features.html)
specifically, you can get pretty close to a full IDE experience, if you're
into that kind of thing.

#### VS Code

VS Code works pretty damn well with Haskell *almost* out of the box. Install:

* the main Haskell plugin and
* the Haskell syntax highlighting plugin

...and you're good. You'll need to do a *little* bit of configuring --
basically point the Haskell plugin to your GHCup installation, which it will
use to manage the language server installation(s). It's an easy way to get
started!

#### Neovim

Any modern vim/neovim setup will give you comparable results, with a bit more
tweaking of course. For neovim, I recommend:

* The [haskell-vim](https://github.com/neovimhaskell/haskell-vim) plugin,
  which greatly improves syntax highlighting and indentation for Haskell over
  the defaults that ship with vim.
* The [nvim-lspconfig](https://github.com/neovim/nvim-lspconfig) plugin, which
  includes predefined configs for various language servers. (Assuming you want
  the IDE-like features the language server provides.) See [the
  haskell-language-server
  section](https://github.com/neovim/nvim-lspconfig/blob/master/doc/server_configurations.md#hls)
  of the plugin's docs for more specific details.
* The [nvim-treesitter](https://github.com/nvim-treesitter/nvim-treesitter)
  plugin, which makes it dead-simple to use fancy newfangled
  [Tree-sitter](https://tree-sitter.github.io/tree-sitter/) parsers for
  Haskell (or any other supported language). Tree-sitter offers a bunch of cool
  benefits which are worth looking into, but at the bare minimum it provides
  *much* improved syntax highlighting. It's great.

These plugins (or equivalent) might be just as good with (a newish version of)
vanilla vim, but I don't know for sure. Give it a shot! YMMV.

#### Other editors

Hopefully it goes without saying that other editors are also probably fine. I
just don't have direct experience. Emacs is always a cool choice. In my Scala
days, I had pretty good luck with IntelliJ, which has a Haskell plugin. Use
whatever works.

### Static analysis

Especially if you're a beginner, and *especially* if you don't have people
reviewing your code, static analysis can be a big help. Suss out
anti-patterns, teach you some common idioms, prevent common classes of bugs,
etc.

Here's what I've been using so far, all of which have been (their own brand
of) helpful:

* [hlint](https://hackage.haskell.org/package/hlint), via the
  [haskell-language-server](https://haskell-language-server.readthedocs.io/en/latest/features.html#hlint-hints).
  You get this for free by default if you use the language server. If not,
  it's still worth checking out.
* [stan](https://github.com/kowainik/stan), an opinionated static analyzer
  which occasionally gives *slightly* controversial advice. Very valuable for
  a beginner! Not necessarily because you need to blindly follow every hint it
  offers, but because it will surface potential issues you didn't even know
  existed. (For example, it never occurred to me that `length` could be a
  partial function! But, I'm also not used to dealing with infinite lists...)
  Like hlint, Stan can be used as a standalone CLI tool or as a plugin for the
  Haskell Language Server (though it may be disabled by default, depending on
  your HLS version).
* Not quite "static analysis," but: `stack build --pedantic`. Same as enabling
  the `-Wall` and `-Werror` GHC options. Might not want to do this all the
  time, but excellent for catching unused code and (potential) bugs. (Also see
  [this great
  article](https://lexi-lambda.github.io/blog/2018/02/10/an-opinionated-guide-to-haskell-in-2018/#warning-flags-for-a-safe-build)
  for more info on good warning flags to enable. (Though [as of
  2022](https://github.com/commercialhaskell/stack-templates/commit/f87a30e61536ca604fafe115665e93f1bbbc734f),
  the default project you get via `stack new` already contains the recommended
  flags. Nice!))

And a special mention for
[ormolu](https://hackage.haskell.org/package/ormolu), the zero-config code
formatter. I also use this via the Haskell language server (it's the default
choice for formatting), but it's easy to use as a standalone tool as well. As
a beginner, I don't have strong (Haskell-specific) code formatting opinions,
but I like the ormolu philosophy and, more than that, I like that it Just
Works. (There are a million other formatters too. Choose one and use it
consistently, is the main thing.)


## Pattern matching

There are a few different pattern matching ideas in Haskell, and they tend to
be a little confused in the explanations I've read so far. Additionally, I've
never been clear which construct is preferred in which case. This section is
my attempt to sort that out.

### Function argument pattern matching and `case` statements

The "lowest level" structure is the `case` statement. These can be used
anywhere, not just in function definitions. For example, these two bits of
code are equivalent:

```haskell
-- "Normal" function arg pattern matching:
head' :: [a] -> a
head' [] = error "No head for empty lists!"
head' (x:_) = x
```

```haskell
-- case statement
head' :: [a] -> a
head' xs = case xs of [] -> error "No head for empty lists!"
                      (x:_) -> x
```

...and in fact, function arg pattern matching is just syntactic sugar for
`case` statements, at least according to *LYAH*. In this case, pattern
matching is more readable and (probably) generally preferred.

### Guards

The third idea -- more of a related concept than a separate "thing" -- is to
use guards. See this example from *LYAH*:

```haskell
bmiTell :: (RealFloat a) => a -> String
bmiTell bmi
    | bmi <= 18.5 = "You're underweight, you emo, you!"
    | bmi <= 25.0 = "You're supposedly normal. Pffft, I bet you're ugly!"
    | bmi <= 30.0 = "You're fat! Lose some weight, fatty!"
    | otherwise   = "You're a whale, congratulations!"
```

"Guards are simply *constraints* for patterns..." is a great way to think
about it. They can be used in both function definitions and `case`
expressions:

> There are two places guards are allowed: function definitions and case
> expressions. In both contexts, guards appear after a pattern and before the
> body, so you use = in functions and -> in case branches, as usual.

From https://stackoverflow.com/a/40836465.

Note that you can use a combo approach: "normal" pattern matching as well as
guards.

> It's also worth mentioning that since pattern guards were added to Haskell
> 2010, you're allowed to mix patterns and guards like so:

```haskell
accumulate_list' :: (Eq a, Num a) => [a] -> ( a -> a -> a ) -> a
accumulate_list' l f
   | []     <- l = 0          --pattern for the empty list case
   | 10 < 5      = 10         --arbitrary regular guard just because
   | (x:xs) <- l = undefined  --pattern for the non-empty case
```

From: https://stackoverflow.com/a/25493823. I find this pretty difficult to
read, personally. (Or maybe this is just a bad example?)  In either case, just
noting it here for reference.

### Pattern matching vs guards

This SO post sums up some best-practices about when to use which construct:
https://stackoverflow.com/a/4156831. Some of the most useful general
recommendations:

> * In general, when in doubt, just stick with pattern matching by default, it's
>   usually nicer. If a pattern starts getting really ugly or convoluted, then
>   stop to consider how else you could write it. Besides using guards, other
>   options include extracting subexpressions as separate functions or putting
>   case expressions inside the function body in order to push some of the
>   pattern matching down onto them and out of the main definition.
> * Definitely don't use guards for things that could be trivially checked with
>   a pattern. Checking for empty lists is the classic example, use a pattern
>   match for that.
> * Definitely use guards when you need to make a choice based on some property
>   that doesn't correspond neatly to a pattern, e.g. comparing two Int values
>   to see which is larger.

### Pattern matching references

* http://learnyouahaskell.com/syntax-in-functions
* https://stackoverflow.com/a/2225811
* https://www.haskell.org/tutorial/patterns.html
* Lesson 17.2.2 in *Get Programming with Haskell*, specifically about guards


## Monad stuff

First off, "Typeclassopedia" is really good, if a bit dense at times, and also
contains SO MANY good links to papers, articles, blog posts, etc:

https://wiki.haskell.org/Typeclassopedia

Many of my notes here are sourced from there.

What's a monad? There are a million explanations for this. *Get Programming
with Haskell* does a good job, I think. Typeclassopedia has links to others.
In particular, this simple demonstration does a pretty good job via a
"trivial" monad (essentially `Identity`):

http://blog.sigfpe.com/2007/04/trivial-monad.html

It sums things up thusly, which is not a bad way to *start* thinking about it:

> So the last question is this: why would you ever wrap data like this? In
> practice people tend not to use the trivial monad very much. Nonetheless,
> you can see how it might be used to represent tainted data. Wrapped data is
> considered tainted. Our API never lets us forget when data is tainted and
> yet it still allows us to do what we like with it.

To go back to the source, so to speak, scroll down to the bottom of the
following page for some crazy (but supposedly readable?) papers introducing
the subject:

https://homepages.inf.ed.ac.uk/wadler/topics/monads.html

And of course, some *LYAH* explanations, which are always fun:

http://learnyouahaskell.com/for-a-few-monads-more

...and the haskell.org "All About Monads" page, which has... a lot:

https://wiki.haskell.org/All_About_Monads

### Some useful monads

* `Maybe`: obviously!
* `Either`: errors!
* `IO`: special magic monad which (I think?) can only be unwrapped by `main`
* [`Reader`](https://hackage.haskell.org/package/mtl-2.3/docs/Control-Monad-Reader.html):
  used to pass around read-only "environment" to functions. ([This
  article](https://fsharpforfunandprofit.com/posts/dependencies-3/) is about
  F#'s Reader, but is still what made the concept "click" for me.)
* [`Writer`](https://hackage.haskell.org/package/mtl-2.3/docs/Control-Monad-Writer-Lazy.html): basically used for logging, or similar operations
* [`State`](https://hackage.haskell.org/package/mtl-2.3/docs/Control-Monad-State-Lazy.html): used to pass around/isolate mutable state (read/write)

### Monad transformers

Different monads don't compose nicely. You can *nest* them (for example, an
`IO Maybe a`), which works well at first but gets increasingly unwieldy as you
add more layers. (And even at two layers it can be pretty annoying.)

That's where *monad transformers* come in. Transformers let you nest (or
"stack") a pile of monads together, and treat that whole composite thing
*itself* as a single monad. It sounds complicated and scary, but in practice
it's actually (surprisingly!) straightforward, clean, and easy.

The type class for monad transformers sums them up pretty well, I think:

```haskell
class MonadTrans t where
  lift :: Monad m => m a -> t m a
```

They're just wrappers! That's it.

#### Using monad transformers

Generally speaking, you rarely (if ever) have to define your own
implementations for these. All the standard monads have them defined already:
`Maybe`, `Reader`, `Either`, etc. Usually just the name with a `T` at the end
(`ReaderT`, e.g.). (`ExceptT` is a notable exception to this rule. No pun,
&c.)

So basically, you can just stick 'em together. For example, if you have a
function that might fail (`Either`), which depends on some read-only
environment (`Reader`), and which does some I/O (`IO`), you can use `ReaderT`
and `ExceptT` monad transformers to create a composite. (Around the "core" of
the `IO` monad. More on this below.)

*How* do you stick 'em together? One way would be just to use a `type` alias,
e.g.:

```haskell
type TripleMonad a = MaybeT (ReaderT Env IO) a
```

But more commonly you'll see folks hide away the messy details behind a
`newtype`, something closer to this:

```haskell
newtype MyApp a = MyA {
    runA :: ReaderT AppConfig (StateT AppState IO) a
} deriving (Monad, MonadIO, MonadReader AppConfig, MonadState AppState)
```

Then, e.g. within a `do` block, you can interact with that type (`TripleMonad`
or `MyApp`, in these cases) as a *single unit* and it all pretty much works
how you'd expect. (With the caveat of having to "lift" certain functions to
the correct layer of the stack, which we'll get into in the "Lifting" section
below.)

#### Order of composition

**IMPORTANT NOTE:** Order matters in monad composition. The "core" (inner)
monads come first, and they work their way out. So if your `ExceptT` comes
before (i.e. further "inside" than) your `StateT`, that state effectively
won't exist if the `ExceptT` comes back as a `Left`. A little confusing, but
important to wrap your head around:

> Intuitively, the monads become "more fundamental" the further inside the
> stack you get, and the effects of inner monads "have precedence" over the
> effects of outer ones.

(From
[Typeclassopedia](https://wiki.haskell.org/Typeclassopedia#Standard_monad_transformers).)

Technically, *any* monad can be the innermost core of your ball of
transformers. But practically speaking, the core is usually an `IO`. And
importantly, `IO` *must* be the core if it exists in your stack at all (as it
can only be unwrapped by `main`).

You'll sometimes also see `Identity` used as the core in its place. (Mostly in
monad transformer tutorials, because it's simple.) But this can also be a
handy way to turn a monad *transformer* into a "regular" monad. For example,
some folks find the error-handling mechanics of `ExceptT` better than a plain
`Either`, so will define a type alias for `ExceptT Identity` and use that
instead of `Either`. Or in real life, too -- the `State` monad for example, is
simply [defined
as](https://hackage.haskell.org/package/transformers-0.6.0.4/docs/src/Control.Monad.Trans.State.Lazy.html#State):

```haskell
type State s = StateT s Identity
```

#### Lifting

You'll do a lot of `lift`ing when working with monad transformers. `lift`
simply pulls one of the "inner" types a single layer up toward the "final"
wrapped type. (You'll often see things like `lift . lift`, e.g., to bring a
value "up" two layers.)

There's also a specific `liftIO` function. This will lift an `IO` value *all*
the way up the stack in a single go. Very handy.

At first all this type juggling is confusing, but the patterns start to clear
up once you've worked with them a little. And you'll find it actually *cleans
up* your code quite a bit. ([Real World
Haskell](https://book.realworldhaskell.org/read/monad-transformers.html)
wisely recommends wrapping your `lift`s in functions for readability and ease
of refactoring.)

However, there's an *even easier way* to use monad transformers, one that's
less brittle and doesn't depend on a specific ordering of transformers. We'll
get into that when we talk about `mtl` below.

#### Monad transformer libraries

Once you've got the concept down, you'll want to actually *use* the things.
Yet another can o' worms! Most of the info I found was 10+ years old, and a
lot has changed since then.

[This SO post](https://stackoverflow.com/q/2769487) starts with a valid
question: "which of the 9+ monad transformer libraries should I use?" (The
accepted answer is already quite out of date, but there's some good context in
there if you're curious how things *used* to be.)

The TL;DR (as I understand it, as of Feb 2024) is:

- There are two main libraries:
  [`transformers`](https://hackage.haskell.org/package/transformers) and
  [`mtl`](https://hackage.haskell.org/package/mtl).
- `transformers` provides the *concrete* monad transformer types (stuff like
  `ReaderT`, `MaybeT`, etc.).
- `mtl` depends on `transformers`, and extends it to add some "extra stuff".
  Namely, type classes, which I'll talk more about below.
- The two libraries used to be at odds, somewhat, so you'll find a lot of
  **outdated** information talking about one "versus" the other. (And all the
  other now-defunct monad transformer libs.) **You can ignore all this
  stuff**, unless you're curious about historical context.

So to tie things back together: everything we've talked about in the previous
monad transformer sections is contained in the `transfomers` library. However,
the "extra stuff" provided by `mtl` can make them even easier to work with.

We'll talk about `mtl` more next!

#### mtl and transformer type classes

The `mtl` library provides *type classes* for monad transformers. Why does
this matter to us? Well, if you're coming from the OOP world, think of it this
way: why is it better to depend on an *interface* rather than a concrete
class? It's pretty much the same thing here: loose coupling, more flexibility,
easier refactoring, depending only on the behaviors that you need. Etc.

And practically speaking: a lot less `lift`ing!

To quote [Monday Morning Haskell](https://mmhaskell.com/monads/transformers#typeclasses):

> ...there are some typeclasses which allow you to make certain assumptions
> about the monad stack below. For instance, you often don't care what the
> exact stack is, but you just need `IO` to exist somewhere on the stack. This
> is the purpose of the `MonadIO` typeclass....
>
> We can use this behavior to get a function to print even when we don't know
> its exact monad:

```haskell
debugFunc :: (MonadIO m) => String -> m ()
debugFunc input = liftIO $ putStrLn ("Successfully produced input: " ++ input)
```

Thanks to the `MonadIO` type class (provided by the `mtl` lib), the above
function would work with *any* of the concrete monad transformer types we
defined above. Or with *any other concrete transformer stack* that contains
`IO`. (Which is pretty much all of them.)

This level of abstraction lets you add or remove layers from your transformer
stack without having to change *anything* in related functions.

And of course you can mix and match:

```haskell
readLatestLogFile :: (MonadIO m, MonadError Error m) => m [RenameOp]
```

The above function depends on having something `IO`-like and `Either`-like.
But beyond that, it doesn't care about the concrete monad type. Cool!

The only downside to this style that I've found is that your function
signatures can get a little unwieldy if you're sticking together too many of
these behaviors. (But that might be a sign you need to break things up a bit
anyway.)

#### Monad transformer resources

Good intro resources I've found on general monad transformer *concepts*:

* [This wikibook
  chapter](https://en.wikibooks.org/wiki/Haskell/Monad_transformers) is
  awesome, finally cemented my understanding. I think. (Deriving your own
  `MaybeT` was key.)
* ["Monad Transformers Step by
  Step"](https://github.com/mgrabmueller/TransformersStepByStep/blob/master/Transformers.lhs),
  a really good paper that walks you through the concepts.
* [Typeclassopedia's](https://wiki.haskell.org/Typeclassopedia#Monad_transformers)
  "Monad Transformers" section is also very good.
* ["Grok Haskell Monad
  Transformers"](http://blog.sigfpe.com/2006/05/grok-haskell-monad-transformers.html),
  a wee little blog post that also does a good job of explaining things.
* [Real World
  Haskell](https://book.realworldhaskell.org/read/monad-transformers.html)'s
  chapter on monad transformers is a great read for concepts and *some*
  practical stuff, but it's fairly out of date, so beware!

And some resources more on the practical side, libraries and tips for *using*
transformers:

* [Monday Morning Haskell](https://mmhaskell.com/monads/transformers)'s post
  on monad transformers.
* [FPComplete](https://www.fpcomplete.com/haskell/tutorial/monad-transformers/)'s
  giant post on the subject, which of course has a *lot* of info.
* [Refactoring to a monad transformer
  stack](https://thoughtbot.com/blog/refactoring-to-a-monad-transformer-stack)
  is a more concrete example of how to go about using these things.
* An overview of [what's *wrong* with using
  them](https://github.com/haskell-effectful/effectful/blob/master/transformers.md),
  from the authors of another effects library,
  [effectful](https://github.com/haskell-effectful/effectful). Even if you
  plan to continue using transformers, these are good caveats to be aware of.
* [mtl is not a monad transformer
  library](https://blog.jle.im/entry/mtl-is-not-a-monad-transformer-library.html),
  a good overview of using "mtl-style", ie depending on *type classes* rather
  than concrete monad transformers.


## Error handling

A good, if brief overview of the different types of errors one might think
about handling (or not), and how they're represented in Haskell:

https://wiki.haskell.org/Handling_errors_in_Haskell

And a longer article, with some good insight and actually useful examples:

https://www.stackbuilders.com/blog/errors-and-exceptions-in-haskell/

As with any programming language, the trick seems to be distinguishing between
the truly "exceptional" errors/exceptions and the expected ones. The expected
ones should be encoded in your dang type signature (`Either`, etc.) if
possible.

Related, this article builds the idea of `Either` up from scratch, shows some
interesting example of error-handling cases:

https://www.schoolofhaskell.com/school/starting-with-haskell/basics-of-haskell/10_Error_Handling

### Exceptions

Haskell does have "normal" exceptions, which can be caught and thrown and so
on. See
[`Control.Exception`](https://hackage.haskell.org/package/base-4.17.0.0/docs/Control-Exception.html).

However, I don't yet grok how best to use these, if at all. I *think* the idea
is to keep them out of pure code entirely, and only use them when dealing with
`IO`. And related to that, the expectation seems to be that any `IO` value
could fail with an exception. (For example, a file doesn't exist, a connection
fails, etc.) So watch out!

As far as *catching* exceptions: this SO post has some good info on the
particulars of how and when to use the various exception-catching methods:
https://stackoverflow.com/a/6009807

### (Avoid) partial functions

These will fail hard, bringing your program crashing down. And from what I've
experienced, there will be no stack trace and it will be difficult to track
down exactly where in the stack the error occurred. (See the "Stack traces?"
section below.)

Examples of partial functions to avoid:

* `head`, which fails on an empty list
* `last`, same as above
* `!!`, the "access the nth elem of a list" function
* `read`, which parses a value out of a string
* ...and probably many others

So what do you do instead? See [this
article](https://wiki.haskell.org/Avoiding_partial_functions) from the Haskell
wiki for good examples of alternatives to these functions. (Notably absent
from that list are [`readMaybe` and
`readEither`](https://hackage.haskell.org/package/base-4.17.0.0/docs/Text-Read.html#v:readMaybe),
which are safe alternatives to `read`.)

For lists specifically, there's a
[`Data.List.Safe`](https://hackage.haskell.org/package/listsafe-0.1.0.1/docs/Data-List-Safe.html)
option as well. But I've found the
[`Data.List.NonEmpty`](https://hackage.haskell.org/package/base-4.17.0.0/docs/Data-List-NonEmpty.html)
type to be even more useful. It's exactly what it sounds like: a list which
must have at least one element.

And this is only somewhat-related, but there's the whole universe of "lens" to
explore, which is likely overkill if you just need to grab an element from a
list (but does also work for that). Plenty of useful stuff:

https://hackage.haskell.org/package/lens

The authors even include a wee bit of code you can use to create your own
lenses for arbitrary types, without adding additional dependencies. Nice!

### Stack traces?

**Update:** Thanks very much to [@unhammer](https://github.com/unhammer) for
taking the time to [point me in the right direction](https://github.com/keithfancher/haskell-notes/issues/1)
re: Haskell stack traces. I'm just going to quote their post directly here:

> you may be interested in
> [HasCallStack](https://ghc.gitlab.haskell.org/ghc/doc/users_guide/exts/callstack.html)
> (also a [blog post](https://maksbotan.github.io/posts/2021-01-20-callstacks.html) if you prefer those over manuals)
> This does require annotating functions with an extra constraint, but I find it useful for things at the edges of the system (DB, network calls).
>
> (Someone made a [plugin](https://github.com/waddlaw/haskell-stack-trace-plugin) that automatically adds it, I haven't tried.)
>
> [As of 9.10, ghc automatically adds traces to exceptions](https://github.com/ghc-proposals/ghc-proposals/blob/master/proposals/0330-exception-backtraces.rst).

The final bit there, added later via an edit -- that GHC automatically adds
traces to exceptions as of version 9.10 -- is beautiful news indeed! 🎉

**Below follows the original section on stack traces.**

By default, one doesn't seem to get stack traces with Haskell. (Maybe this has
something to do with lazy eval? I don't know.) You'll get a one-line error and
maybe the line number of the initial source of the error (i.e. the unit test
that was running), but nothing more. Not super helpful.

Apparently there are various compile-time options AND runtime options that can
enable stack traces. From a SO post:

> You can compile your program with profiling enabled and automatic cost
> centers for better traces: `-prof -fprof-auto` and run it with `+RTS -xc`,
> then you will get the sequence of calls that leads to your error.

Again, note that there are options for both *compiling* and *running* your
program here to get a stack trace. You need both.

Or, another option:

> With GHC 8.0.1 and better, just compile with the `-g` flag. No need for
> profiling or cost centers.

This enables "DWARF" support. See [this blog
post](https://www.haskell.org/ghc/blog/20200403-dwarf-1.html) for more
information. I don't fully understand the trade-offs here yet.

Also, some more (general) info here: https://wiki.haskell.org/Debugging.

Frankly, I'm still not sure what the "right" thing to do is, overall.
Certainly one doesn't want to always have profiling enabled. Right? (My
current approach is to hunt down and destroy any code that *might* throw an
error, which I guess is ideal anyway.)


## Language extensions

Language extensions seemed totally bananas to me at first. Maybe they still
do, but I'm getting used to it. In short, as I understand it, they're simply
"add-ons" to the official Haskell spec, which tends to be pretty conservative.
(In theory, certain extensions might make it into the next version of the
spec, so it's a kind of proving ground, perhaps?)

In practice, being able to change the behavior of the language, more or less
ad hoc, *somehow* doesn't cause horrible problems. And there are a handful of
"standard" extensions that you'll see used in almost every project.

One can enable extensions with a compiler flag, using `LANGUAGE` pragmas at
the top of a given file, or for a whole project in your
`package.yaml`/`.cabal` file. Opinions are mixed about what's the "best" way.
(I've been doing it on a per-project basis. It's just simpler.)

Here's a sampling of useful extensions I've discovered so far:

* `OverloadedStrings`: string literals play well with other types,
  specifically (for me) `Text`. This is the only extension I've used in
  *every* project.
* `DuplicateRecordFields`: allow definition of record types with
  identically-named fields.
* `NoImplicitPrelude`: don't use the default Haskell `Prelude`. Sometimes
  handy.
* `StrictData`: make fields of data types defined in the current module strict
  by default. There are all kinds of trade-offs both ways, but this is a good
  thing to know about.
* `DeriveGeneric`: I've barely scraped the surface of this one.
  [Here's](https://blog.ocharles.org.uk/posts/2014-12-16-derive-generic.html)
  an article that goes into it a bit. Mostly, I've just used this to magically
  make my types instances of `FromJSON` and `ToJSON`.

Note that, **as of GHC 9.2.1**, there's a [`GHC2021`
meta-extension](https://downloads.haskell.org/~ghc/9.2.1/docs/html/users_guide/exts/control.html#extension-GHC2021)
which is enabled by default:

> GHC blesses a number of extensions, beyond Haskell 2010, to be suitable to
> turned on by default. These extensions are considered to be stable and
> conservative.
>
> `GHC2021` is used by GHC if neither `Haskell98` nor `Haskell2010` is turned
> on explicitly. Since later versions of GHC may use a later `GHC20xx` by
> default, users are advised to declare the language set explicitly with
> `-XGHC2021`.

Although it *works* to enable `GHC2021` as an extension, it's actually
supposed to be set as a `language` in your `package.yaml` / `.cabal` file.
[This article](https://raehik.github.io/2022/10/07/ghc2021-in-2022.html)
covers `GHC2021` really well, including how to enable it and info about some
other useful extensions that didn't make the cut.

Some more quality reading on extensions:

* [The official GHC
  docs](https://ghc.gitlab.haskell.org/ghc/doc/users_guide/exts.html), which
  aren't so great for opinionated help but are great for reference.
* [This big-ass guide](https://limperg.de/ghc-extensions/) from 2018, which
  groups the extensions into "tracks" and gives some good info.
* [The extension
  section](https://lexi-lambda.github.io/blog/2018/02/10/an-opinionated-guide-to-haskell-in-2018/#any-flavor-you-like)
  of the "Opinionated Guide to Haskell in 2018", which is a great overview of
  the "good"/recommended extensions. (At least as of 2018. Not sure how much
  has changed of late.)


## Everyday programming tasks

All the boring everyday programming stuff you need to do is possible in
Haskell, and not any more difficult than in any other language, at least in my
(limited!) experience.

In addition to the sections below, check out the [State of the Haskell
ecosystem](https://github.com/Gabriella439/post-rfc/blob/main/sotu.md)
document for a massive overview of how Haskell stacks up in various
programming domains. A really good read, with a ton of useful links. And
similarly, check out [Consider
Haskell](https://gilmi.me/blog/post/2020/04/28/consider-haskell), a blog post
that presents a much more succinct take on Haskell's strengths and everyday
usability.

### CLI arguments

For the simplest use-cases, you can just
[`getArgs`](https://hackage.haskell.org/package/base-4.17.0.0/docs/System-Environment.html#v:getArgs),
which gives you back an `IO [String]`. Very easy to use in your `main`. For
anything more complex than that, you'd likely want to use one of the many
libraries available.

The unfortunately named
[optparse-applicative](https://www.stackage.org/package/optparse-applicative#quick-start)
is probably the most widely-used. At first glance, it looks complicated (and
it has the word "applicative" in the name), but it was actually super-simple
to get up and running. The "quick start" (linked above) will get you a long
way. It can handle pretty much any complex use-case you can throw at it, but
is also great for simple stuff.

[This blog
post](https://thoughtbot.com/blog/applicative-options-parsing-in-haskell) was
also very helpful, and has some good examples of optparse-applicative in
action. (In particular, it has the clearest example of using sub-commands in a
CLI app that I was able to find.)

#### A special note on variable-length argument lists

In the
[Arguments](https://www.stackage.org/package/optparse-applicative#arguments)
section of the optparse-applicative docs, you'll see a lightning-fast
explanation of the `some` and `many` combinators. This was not clear to me at
all from the docs, but:

* `some`: used for *one* or more arguments
* `many`: used for *zero* or more arguments

Also, a very important note: **do not** use `some` or `many` in conjunction
with `value` (which sets the default value for an option). If you do, your
program will simply hang. (The only place I've seen this specifically
mentioned is in [this
comment](https://stackoverflow.com/questions/34889516/optparse-applicative-option-with-multiple-values/34894035#comment102633514_34894035)
on a related S.O. answer. Not sure why this isn't loudly called out in the
docs.)

#### Other libraries

* [optparse-simple](https://www.stackage.org/package/optparse-simple) is built
  on optparse-applicative, but cuts out some boilerplate for simple use-cases.
* [cmdargs](https://hackage.haskell.org/package/cmdargs) is also popular and
  supposedly good, but I haven't tried it!
* [simple-get-opt](https://hackage.haskell.org/package/simple-get-opt) is
  also, well... simple.
* Check out this
  [meta-list](https://wiki.haskell.org/Command_line_option_parsers) from the
  haskell.org wiki! Good comparison of different options.

### Unit testing

[HUnit](https://hackage.haskell.org/package/HUnit) exists, but after a short
trial run I ditched it. HUnit tests can wind up looking like an exaggerated
parody of unreadable code, e.g.:

```haskell
tests = test [ "test1" ~: "(foo 3)" ~: (1,2) ~=? (foo 3),
               "test2" ~: do (x, y) <- partA 3
                             assertEqual "for the first result of partA," 5 x
                             partB y @? "(partB " ++ show y ++ ") failed" ]
```

After poking around some more, I found [Hspec](https://hspec.github.io/). It
favors readable tests over terseness and has some other handy features, nicer
output, and integrates well with HUnit tests if you want to mix/match.

Separately, there's this odd bird called
[QuickCheck](https://hackage.haskell.org/package/QuickCheck). You can use it
by itself or with any other test library/framework. It does "random testing of
program properties". A cool idea, but I haven't used it much yet.

(My intuition here is that you'd have to be careful not to rewrite the logic
of your system-under-test in order to programmatically test that system. Many
of the QuickCheck examples I've seen do just that. But still seems handy!)

Other resources:

* [Setting up multiple test suites](https://stackoverflow.com/a/43264723) with
  Stack. For example, unit *and* integration tests.
* [Tasty](https://hackage.haskell.org/package/tasty), another popular Haskell
  testing framework (which I haven't tried yet).
* [Using types to unit-test in
  Haskell](https://lexi-lambda.github.io/blog/2016/10/03/using-types-to-unit-test-in-haskell/)
  -- some simple, and then some not-so-simple approaches to drawing "seams" in
  your code for easier testing/mocking. See also [this related
  article](https://lexi-lambda.github.io/blog/2017/06/29/unit-testing-effectful-haskell-with-monad-mock/)
  by the same author, sort of a follow-up. Also includes an overview of their
  `monad-mock` library.
* [Another article](https://making.pusher.com/unit-testing-io-in-haskell/)
  about unit-testing IO code in Haskell.

### JSON parsing

Use [Aeson](https://hackage.haskell.org/package/aeson)! (In Greek mythology,
Aeson is the father of Jason. Get it?)

Some good Aeson resources:

* [This
  cheat sheet](https://williamyaoh.com/posts/2019-10-19-a-cheatsheet-to-json-handling.html)
  succinctly covers just about every use-case you could imagine.
* [A good introduction](https://www.fpcomplete.com/haskell/library/aeson/)
  from FPComplete.
* [Another fantastic cheat sheet](https://stackoverflow.com/a/40491001), this
  time about converting among `String`, `Text`, and `ByteString` -- the lazy
  *and* strict varieties. (Aeson uses lazy `ByteString`, so this winds up being
  handy/necessary.)
* [Easy JSON in Haskell](https://blog.drewolson.org/easy-json), a good lil
  intro to `lens-aeson`. If you have to wrangle some deeply-nested stuff,
  seems like the way to go.

### Parsing in general

Use [Parsec](https://hackage.haskell.org/package/parsec). Super cool.

* The [`Text.Parsec`](https://hackage.haskell.org/package/parsec-3.1.16.1/docs/Text-Parsec.html)
  package docs are a great place to start.
* You'll use the [`Text.Parsec.Char`](https://hackage.haskell.org/package/parsec-3.1.16.1/docs/Text-Parsec-Char.html)
  character parsers a lot.
* [Intro to Parsing with Parsec](http://jakewheat.github.io/intro_to_parsing/)
  was also quite useful. It's packed with examples, and I really like how the
  author shows how to write equivalent parsers in several different styles.
* [Write Yourself a Scheme](https://en.wikibooks.org/wiki/Write_Yourself_a_Scheme_in_48_Hours/Parsing)
  naturally includes a section on parsing. However, it uses the legacy
  `parsec-2` API. Also, its code might not be the best example to follow,
  generally speaking. Still: it never hurts to see more examples!

### Time and dates

Use the [`time`](https://hackage.haskell.org/package/time-1.9.2) library. The
[Quick
Start](https://hackage.haskell.org/package/time-1.9.2/docs/Data-Time.html)
from its docs is a really useful big-picture overview of the types involved,
should get you pretty far.
(TL;DR: The `UTCTime` type is your bread-and-butter.)

Other than the official docs, [this
article](https://two-wrongs.com/haskell-time-library-tutorial) gives a
fantastic overview / cheat-sheet of common date-time tasks and how to
accomplish them.

### HTTP requests

For simple stuff, (probably?) use
[Network.HTTP.Simple](https://hackage.haskell.org/package/http-conduit-2.3.8/docs/Network-HTTP-Simple.html).
For less simple stuff, [wreq](https://hackage.haskell.org/package/wreq)?
However, wreq uses `lens`, which is a whole other thing to get into.

### Working with text

It's a little counter-intuitive, but as a general rule: do **not** use
`String` when working with text in Haskell. The `String` type is simply a
`List` of characters, and tends to have terrible performance with text
operations.

Instead, use
[`Data.Text`](https://hackage.haskell.org/package/text-2.0.1/docs/Data-Text.html)
(and its related modules,
[`Data.Text.IO`](https://hackage.haskell.org/package/text-2.0.1/docs/Data-Text-IO.html),
etc.). Strict by default, performant, easy to use.

It's fine (and convenient!) to use `String` while you're learning, but for
anything "real", just stick with `Text`. Like, everywhere.

(Note that the
[`OverloadedStrings`](https://ghc.gitlab.haskell.org/ghc/doc/users_guide/exts/overloaded_strings.html)
language extension makes this transition pretty painless. It simply makes
string literals in your code a bit more flexible. Recommended.)

### Debugging

So far, all of my debugging needs have been met by the venerable
[`Debug.Trace`](https://hackage.haskell.org/package/base-4.14.0.0/docs/Debug-Trace.html)
package. It's a continuation of the time-honored tradition known to some as
"printf debugging". It's simple and effective!

You may be thinking: what about pure functions? Fantastically, it still Just
Works:

> The `trace` function should only be used for debugging, or for monitoring
> execution. **The function is not referentially transparent**: its type
> indicates that it is a pure function but it has the side effect of
> outputting the trace message.

(Emphasis mine.)

For something more interactive, the [GHCi
debugger](https://downloads.haskell.org/~ghc/9.4-latest/docs/users_guide/ghci.html#the-ghci-debugger)
looks pretty cool, but I've yet to try it.

Some related resources:

* [A guide to debugging](https://wiki.haskell.org/Debugging) from the
  haskell.org wiki.
* A section from the GHCi debugger docs about [debugging
  exceptions](https://downloads.haskell.org/~ghc/9.4-latest/docs/users_guide/ghci.html#debugging-exceptions).
* Some more [debugging tips and
  tricks](https://haskell.dev/article/Debugging_and_testing_in_Haskell_Tips_and_tricks.html).
* A [StackOverflow
  post](https://stackoverflow.com/questions/6724434/how-to-debug-haskell-code)
  with a ton of useful resources and advice. (Look at all the answers, not
  just the accepted one.)

### Concurrency

[Software transactional memory](https://hackage.haskell.org/package/stm) is
pretty magical. Give it a shot.

* [A good intro to
  STM](https://www.schoolofhaskell.com/school/advanced-haskell/beautiful-concurrency/1-introduction),
  but which also assumes you don't know any Haskell. Still, easy to skim the
  "what's this monad stuff" parts to get to the meat.
* [An even briefer intro to
  STM](http://computationalthoughts.blogspot.com/2008/03/some-examples-of-software-transactional.html)
  with some decent examples.
* Be sure to check out the [Single-machine
  Concurrency](https://github.com/Gabriella439/post-rfc/blob/main/sotu.md#single-machine-concurrency)
  section of the "State of the Haskell ecosystem" doc. Great explanation and
  links to plenty of other great resources.


## Miscellaneous good reads

* [An opinionated guide to Haskell in
  2018](https://lexi-lambda.github.io/blog/2018/02/10/an-opinionated-guide-to-haskell-in-2018/)
  -- really good overview, context, and advice for a beginner from someone who
  clearly has experience in the trenches. Great stuff like: "Warning flags for
  a safe build", "Libraries: a field guide", and a whole big ol' section on
  language extensions. Things have probably changed a bit since 2018, but I
  still found this really valuable.
* [State of the Haskell ecosystem](https://github.com/Gabriella439/post-rfc/blob/main/sotu.md),
  which I've mentioned a few other times in this document ('cause it's great).
  A really useful way to discover libraries and problem-solving approaches in
  Haskell. Hasn't been updated in a couple years, but I don't know if it needs
  to be.
* [Three Layer Haskell
  Cake](https://www.parsonsmatt.org/2018/03/22/three_layer_haskell_cake.html)
  -- a good overview of a good approach to designing Haskell applications. See
  also [Invert Your
  Mocks](https://www.parsonsmatt.org/2017/07/27/inverted_mocking.html), a
  semi-related article by the same author about factoring pure code out of
  your impure code (among other things).
* [The ReaderT Design
  Pattern](https://www.fpcomplete.com/blog/2017/06/readert-design-pattern/),
  also related to above.
* [An overview of "tagless
  final"](https://www.reddit.com/r/scala/comments/s6ih9p/comment/ht5z2rd/?utm_source=share&utm_medium=web2x&context=3).
  This post is from `r/scala`, but is still applicable/useful for
  understanding the concepts.
* [Design patterns in
  Haskell](http://blog.ezyang.com/2010/05/design-patterns-in-haskel/): a
  mapping of sorts from the classic "Gang of Four" design patterns into the
  world of functional programming. Surprisingly useful to start shifting one's
  thinking. (Spoiler alert: "first-class functions" is the answer to so many
  problems!)
* [Writing a game in
  Haskell](https://joevargas.name/blog/2018-02-28-A-Game-in-Haskell.html): a
  great, wonderfully-detailed blog post about building an SDL-based game in
  Haskell.
* [Module organization guidelines for Haskell
  projects](https://www.haskellforall.com/2021/05/module-organization-guidelines-for.html).
  Some good opinionated best-practices.
* [A massive SO post](https://stackoverflow.com/a/1016986) about "getting
  started with Haskell" that goes way beyond getting started!
* [Joyful Haskell](https://joyful.com/Haskell): a fantastic resource for
  finding other Haskell resources. (The [Haskell games](https://joyful.com/Haskell+games)
  section in particular is awesome!)
* [A clear explanation](https://stackoverflow.com/a/384919) about the
  differences between the `foldr`, `foldl`, and `foldl'` functions.


## Document meta

[This document](https://github.com/keithfancher/haskell-notes/blob/master/haskell-notes.md)
© 2022 by [Keith Fancher](https://github.com/keithfancher) is licensed under
[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
