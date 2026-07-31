# CS-5313 Formal Language Theory — Lecture Notes

Personal notes taken during lectures, Spring 2024.

## Grade Summary

| Component | Score |
| --- | --- |
| Midterm | 72.15% (14.43 / 20.00) |
| Quizzes | 48% (9.12 / 19.00) |
| Assignments | 76.36% (10.69 / 14.00) |
| Programming Assignments | 65.12% (11.07 / 17.00) |
| Final | N/A |
| Exercises | N/A |
| **Total** | **64.73% (45.31 / 70.00)** |

*Course upper-quartile total was 77.86% (54.50 / 70.00).*

## Class #1 — 01-18-23: Regular Expressions & Finite State Machines

- Regular expressions define the smallest set of formal languages; acceptors vs. generators
- Finite State Machine: `M = (K, Σ, δ, s, A)`
  - `K`: set of states, `Σ`: alphabet, `s`: start state, `A`: set of accepting states, `δ`: transition function
  - Example: `K = {q0, q1}`, `Σ = {even, odd}`, `s = q0`, `A = {q1}`, `δ(q0, odd) = q1`
- A language is regular iff it is accepted by some FSM
- Example: `L = {w ∈ {a, b} : every a is immediately followed by a b}`, expressed as `(b*ab+)*`; a "dead state" (q2) captures rejecting paths

## Class #3 — 01-25-24: Determinism

- Deterministic: for each input and state, at most one possible transition
- DFSMs are always deterministic
- NDFSMs can still behave deterministically even with epsilon transitions

## Class #4 — 01-30-24: Regular Expressions as Language Definitions

- `∅`, `ε`, and every element of `Σ` are regular expressions
- Semantic interpretation function assigns meaning (a language) to a regular expression:
  - `L(∅) = ∅`, `L(ε) = {ε}`, `L(c) = {c}` for `c ∈ Σ`, `L((a)) = L(a)`
- Every regular expression has a corresponding FSM, and every FSM has a corresponding regular expression

### Programming Assignment 1 — NDFSM simulation

```
eps(q: state) =
    result = {q}
    while there exists p in result, r not in result, and transition (p, ε, r) in D:
        insert r into result
    return result

ndfsmsimulate(M = (K, Σ, D, s, A): NDFSM, w: string) =
    st = eps(s)
    repeat:
        c = get-next-symbol(w)
        if c != end-of-file:
            st1 = {}
            for each q in st:
                for each r such that (q, c, r) in D:
                    st1 = st1 ∪ eps(r)
            st = st1
            if st == {}: exit
    until c == end-of-file
    if st ∩ A != {}: accept else reject
```

Cost analysis: processing string `w` takes `|w|` passes through the main loop. Worst case, `M` occupies all states simultaneously with transitions between every pair, so each pass costs `O(|K|²)`, for a total of `O(|w| · |K|²)`.

## Class #5 — 02-01-24: FSM ↔ Regex, State Minimization

- Converting FSM to regex requires a fully-connected graph — add `∅` as the label for non-existent transitions between states
- State minimization: (1) remove unreachable (dead) states, (2) remove redundant states
- Equivalence of strings with respect to a language `L`

## Class — 02-06-24: State Minimization Continued

- State minimization of FSMs; equivalence of languages

## Class — 02-08-24: Canonical Forms & DFSM Minimization Code

Iteratively developed a DFSM-minimization program in Python:

- `parse_dfsm_specification(input_file)`: reads the alphabet, transition table, and final states from a spec file
- `write_dfsm_specification(...)`: writes a (possibly minimized) DFSM back out in the same format
- `min_dfsm(...)`: implements state-equivalence partitioning (repeatedly splitting state classes by transition behavior until no class changes) to produce the minimal DFSM, then rebuilds the transition table and final states from the resulting partition
- Final version (`main.py`) takes `<input_file> <output_file>` as CLI args and pipes parse → minimize → write

## Midterm Syllabus

- Convert NDFSM → DFSM
- Convert to minimal-state DFSM
- Pumping theorem: `|w| ≥ k` ⟹ `w` can be pumped
- Closure properties
- Regular expressions
- Context-Free Grammars: definition, derivation, ambiguity (of grammars, parse strings, and language), regular grammar, recursive/embedded grammars

## Midterm Prep — Theory of Computation Basics

- Hierarchy (loosely): FSM ⊂ Context-Free Language ⊂ Turing Machine ⊂ Undecidable
- Symbols → Alphabet (`{a, b}`) → String (`ab`, `abb`) → Language (a set of strings, e.g. `{00, 01, 10, 11}`)
- `Σ⁰ = {ε}`; `Σ¹` = all length-1 strings over `Σ`; cardinality of `Σⁿ = 2ⁿ` for a binary alphabet
- `Σ*` = set of all strings of all lengths over `Σ`
- Finite automata: least memory, simplest computational model
  - With output: Moore, Mealy machines
  - Without: DFA, NFA, ε-NFA
- DFA 5-tuple: `{Q, Σ, q0, F, δ}` — states, alphabet, start state, final states, transition function `Q × Σ → Q`

**Worked examples:**
- `L1` = strings starting with 0
- DFA accepting all length-2 strings over `{0, 1}`: `L = {00, 01, 10, 11}`
- DFA accepting all strings over `{a, b}` except those containing `aabb`: build the DFA that accepts strings *containing* `aabb`, then flip final/non-final states to get the complement

### Regular languages

- A language is regular iff some FSM recognizes it
- Non-regular languages require memory (e.g. to count/store strings) that an FSM can't provide
- Operations: union (set union), concatenation (pairwise string concatenation), star (`L*` — all finite concatenations, including `ε`)
  - Example: `A = {pq, r}`, `B = {t, uv}` → `A ∪ B = {pq, r, t, uv}`, `A·B = {pqt, pquv, rt, ruv}`, `A* = {ε, pq, r, pqr, rpq, pqpq, ...}`
- Theorems: the class of regular languages is closed under union and under concatenation

### Non-deterministic finite automata (NFA)

- Deterministic: exactly one next state per (state, input) pair, no choice/randomness
- Non-deterministic: multiple possible next states (conceptually explored in parallel), and `ε`-transitions allowed
- NFA 5-tuple: `{Q, Σ, q0, F, δ}` with `δ: Q × Σ → 2^Q`
- NFA accepts if *any* run ends in a state that includes at least one final state
- Undefined transitions implicitly go to a dead/trap state (unlike DFA, where every transition must be defined)
- Every DFA is an NFA, but not vice versa — however every NFA has an equivalent DFA (subset construction)

### DFA minimization

- Goal: the DFA with the minimum number of states
- Equivalence: two states are equivalent if, for every string `x`, both lead to a final state or both lead to a non-final state
  - `|x| = 0` → 0-equivalent; `|x| = 1` → 1-equivalent; etc.
- All equivalent states collapse into one
- Steps: build the transition table → 0-equivalence splits `{non-final states}` vs. `{final states}` → 1-equivalence splits further by next-state behavior on each symbol → repeat (2-equivalence, 3-equivalence, ...) until no change → each resulting set is a unique state in the minimal DFA

### Table-filling method (Myhill–Nerode theorem)

1. Build a table of all state pairs `(P, Q)`
2. Mark all pairs where `P ∈ F` and `Q ∉ F` (or vice versa)
3. If an unmarked pair `(P, Q)` has some input `x` such that `(δ(P, x), δ(Q, x))` is marked, mark `(P, Q)` too — repeat until no more marks can be made
4. Combine all unmarked pairs into single states in the minimal DFA

### Finite automata with output

- **Mealy machine** `(Q, Σ, Δ, δ, λ, q0)`: output function `λ: Σ × Q → Δ`; output string length equals input length
- **Moore machine** `(Q, Σ, Δ, δ, λ, q0)`: output function `λ: Σ → Δ`; output string length is input length + 1
- Moore → Mealy: associate each state's output with the transition into it
- Mealy → Moore: push each transition's output onto the destination state; if a state would need multiple different outputs, split it into multiple states (state count increases)

### Epsilon-NFA

- 5-tuple `{Q, Σ, q0, δ, F}` with `δ: Q × (Σ ∪ {ε}) → 2^Q`
- Every state reaches itself via `ε`
- Converting to an equivalent NFA uses the **ε-closure** (`ε*`): all states reachable from a state using only `ε`-transitions

### Regular expressions

- Any terminal symbol is a regular expression; union, concatenation, and iteration (`R*`) of regular expressions are also regular expressions
- Identities: `∅ + R = R`; `∅R = R∅ = ∅`; `εR = Rε = R`; `ε* = ε`, `∅* = ε`; `R + R = R`; `R*R* = R*`; `RR* = R*R`; `(R*)* = R*`; `ε + RR* = ε + R*R = R*`; `(PQ)*P = P(QP)*`; `(P+Q)* = (P*Q*)* = (P*+Q*)*`; `(P+Q)R = PR + QR`
- **Arden's theorem**: if `P`, `Q` are regular expressions over `Σ` and `P` does not contain `ε`, then `R = Q + RP` has the unique solution `R = QP*`
  - Derivation: `R = Q + RP = Q + QP*P = Q(ε + P*P) = QP*`
- Regex → FSM construction patterns: `a+b` (branch), `ab` (chain), `a*` (self-loop), `ba*b`, `(a+b)c`, `a(bc)*`
- Two automata are equivalent iff, for every reachable state pair, both are final or both are non-final (and start-state finality must match)

### Pumping lemma

- Used only to *disprove* regularity (never to prove it)
- If `A` is regular, there exists a pumping length `p` such that any string `s ∈ A` with `|s| ≥ p` can be split into `s = xyz` where `xyⁱz ∈ A` for all `i ≥ 0`, `|y| > 0`, and `|xy| ≤ p`
- Proof by contradiction: assume `A` is regular ⟹ pumping length `p` exists ⟹ find a specific `s`, `|s| ≥ p`, such that *no* valid split `xyz` satisfies all three pumping conditions ⟹ contradiction
- Classic example: `A = {aⁿbⁿ | n ≥ 0}` is not regular — proved via `s = a^p b^p`

### Regular grammars & the Chomsky hierarchy

| Type | Grammar | Language | Automaton |
| --- | --- | --- | --- |
| 0 | Unrestricted | Recursively enumerable | Turing machine |
| 1 | Context-sensitive | Context-sensitive | Linear bounded automaton |
| 2 | Context-free | Context-free | Pushdown automaton |
| 3 | Regular | Regular | Finite state automaton |

- Grammar 4-tuple: `G = (V, T, S, P)` — variables, terminals, start symbol, production rules; each rule `A → β` has at least one `A ∈ V`
- Right-linear grammar: productions of the form `A → xB`, `A → x`; left-linear: `A → Bx`, `A → x`
- The set of all strings derivable from a grammar is the language it generates

### Context-free languages (CFL)

- A CFL is a language generated by some CFG; the set of CFLs equals the set of languages accepted by a PDA
- 4-tuple: `G = (V, Σ, S, P)`; production `A → α` where `α ∈ (V ∪ Σ)*` and `A ∈ V`
- Membership test: start from `S`, repeatedly replace variables with matching productions until the target string is generated or no productions remain applicable

### Derivation trees

- An ordered, rooted tree representing a string's derivation from a CFG; root = start symbol, internal vertices = non-terminals, leaves = terminals
- Leftmost derivation tree: always expand the leftmost variable; rightmost: always expand the rightmost variable
- **Ambiguous grammar**: a string `w` has two or more distinct derivation trees

### Simplification (reduction) of CFGs

Goal: remove unneeded productions/symbols, plus null and unit productions.

**Phase 1** — ensure every variable derives some terminal string:
1. `W1` = symbols that derive some terminal string directly; `i = 1`
2. `Wi+1` = `Wi` plus symbols that derive something in `Wi`
3. Repeat, incrementing `i`, until `Wi+1 = Wi`
4. Keep only productions built entirely from symbols in the final `Wi`

**Phase 2** — ensure every symbol appears in some sentential form reachable from `S`:
1. `Y1 = {S}`, `i = 1`
2. `Yi+1` = `Yi` plus all symbols derivable from `Yi`, keeping the productions used
3. Repeat until `Yi+1 = Yi`

**Removing unit productions** (`A → B`, both non-terminals):
- For each `A → B`, add `A → x` for every `B → x` in the grammar, then delete `A → B`; repeat until none remain

**Removing null productions** (`A → ε`):
- For every production containing `A` on the right-hand side, add a version with that occurrence of `A` removed (accounting for `ε`), then add the resulting productions to the grammar
