# Sexy
**((real 'programs) have.curves)**

Sexy is an object-oriented dialect of Lisp inspired by Scheme, Self, and Perl.

The name is a play on "S-expressions".

Below is a detailed manual on the core data types, operators, objects, and functions of the language. Here is a [[TL;DR|tldr]].

## Core Data Types

[[null|null]] [[bool|bool]] [[int|number]] [[number|number]] [[rune|rune]] [[symbol|symbol]] [[text|text]] [[pair|pair]] [[vector|vector]] [[record|record]] [[fn|function]] [[operator|operator]] [[env|environment]] [[stream|stream]] [[fs-socket|fs-socket]] [[tcp-socket|tcp-socket]] [[object|object]]

## Global Operators

[[def|def]] [[quote|quote]] [[if|if]] [[seq|seq]] [[set!|set!]] [[operator|operator]] [[fn|function]] [[wall|wall]] [[gate|gate]] [[capture|capture]] [[guard|guard]] [[error|error]] [[ensure|ensure]] [[load|load]] [[macro|macro]] [[fun|fun]] [[use|use]] [[syntax|syntax]] [[lib|lib]] [[thunk|thunk]] [[and|and]] [[or|or]] [[let|let]] [[cond|cond]] [[qq|qq]] [[qw|qw]] [[with-gensyms|with-gensyms]] [[when|when]] [[case|case]] [[while|while]] [[for|for]] [[each|each]] [[delay|delay-force]] [[assert|assert]] [[gen|generic]] [[spec|generic]] [[env|env]] [[opt|opt]] [[rest|rest]] [[return|return]] [[matrix|matrix]] [[#|matrix]] [[_|_]] [[:|:]] [[reader literals|reader]] 

## Global Objects and Functions

[[+|arithmetic]] [[-|arithmetic]] [[*|arithmetic]] [[/|arithmetic]]  [[div|arithmetic]] [[rem|arithmetic]] [[mod|arithmetic]] [[is?|equality]] [[=|equality]] [[!=|equality]] [[>|comparison]] [[>=|comparison]] [[&lt;|comparison]] [[&lt;=|comparison]] [[and?|and?]] [[or?|or?]] [[not|not]] [[nand|nand]] [[nor|nor]] [[xor|xor]] [[isa?|isa?]] [[null?|null]] [[bool?|bool]] [[num?|number]] [[int?|number]] [[nint?|number]] [[rune?|rune]] [[fn?|function]] [[symbol?|symbol]] [[vector?|vector]] [[text?|text]] [[pair?|pair]] [[list?|pair]] [[pair|pair]] [[list|pair]] [[vector|vector]] [[record|record]] [[object|object]] [[identity|identity]] [[append|append]] [[cat|cat]] [[send|send]] [[resend|resend]] [[force|delay-force]] [[seal|seal]] [[apply|apply]] [[papply|papply]] [[compose|compose]]  [[gensym|gensym]] [[range|range]] [[rand|rand]] [[ndx|ndx]] [[repl|repl]] [[uuid|uuid]] [[parse|parse]] [[math|math]] [[json|json]] [[make-env|make-env]]

## Operating System Interface

[[sys|sys]] [[sys.env|sys.env]] [[sys.fs|sys.fs]] [[sys.net|sys.net]] [[sys.proc|sys.proc]] [[sys.signal|sys.signal]]

