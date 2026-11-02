# Models of language

We use a mathematical model to investigate a linguistic phenomenon through
an explicit representation. The model makes selected relations available
for analysis. Its results become linguistic results through the
correspondence we established with the phenomenon.

## From a phenomenon to an interpretable result

We can distinguish five steps:

1. We identify the linguistic question.
2. We describe the relevant observations, choosing units and boundaries.
3. We construct mathematical objects, relations and operations.
4. We obtain a result within that model.
5. We interpret the result through the model's correspondence with the
   original question.

The second step matters. A sequence of written tokens, for example, is
already a description of a linguistic event. Choosing those tokens is
part of our representation, not an invisible preliminary.

## Two models can answer different questions

Consider this small invented collection:

```text
the cat sleeps
the dog sleeps
the cat runs
```

We can propose a simple grammar whose sentence pattern is determiner,
noun, verb. We give it the determiner `the`, nouns `cat` and `dog`, and
verbs `sleeps` and `runs`. Under those explicit assumptions the grammar
generates four sentences, including `the dog runs`, which the collection
does not contain. This is a modelling choice, not a conclusion forced by
the three observed sentences.

We can instead count tokens. In the nine-token collection, `the` appears
three times, `cat` and `sleeps` twice, and `dog` and `runs` once. A model
that generates fixed three-token sequences by drawing each word
independently from these relative frequencies describes that frequency
distribution but also assigns positive probability to orders that our
grammar excludes.

The grammar describes a chosen pattern of admissible sequences without
specifying their relative frequencies. The independent-word model
describes relative frequencies without representing that sentence
structure. Neither result makes the other model pointless: they expose
different aspects of our question.

## What the model leaves out

We ask which properties are represented, which are omitted, and which
belong to the mathematical construction rather than the language.
Comparing models of the same phenomenon helps make those distinctions
visible. A useful model can omit an important aspect when that aspect
does not answer the question we are currently investigating.

This example is an original teaching illustration. It applies the book's
modelling distinctions; it is not one of its worked examples or a complete
theory of natural language.

## Sources

Solomon Marcus, Edmond Nicolau and Sorin Stati, _Introducción en la
lingüística matemática_, translated by Ramon Cerdá, Editorial Teide,
1978. Chapter 3, especially §§3.1–3.5, printed pp. 75–79, and §3.7,
printed pp. 82–83. In the supplied 406-page PDF these correspond to
PDF pp. 92–96 and 99–100.
