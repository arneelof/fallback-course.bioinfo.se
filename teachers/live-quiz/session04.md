<!-- hand-written: ten quick questions for the final ten minutes of Session 4.
     Each runs once. The revision title keeps the earlier quiz and its recorded responses separate.
     scripts/pick_live_quizzes.py leaves hand-written files alone. -->

# Session 4: Sequence Alignment (2027 review)

## 1. Human β-globin and mouse α-globin descend from copies created by a duplication before the human–mouse split. What is their relationship?

mode: once

- [ ] Orthologs separated by the human–mouse split
- [ ] Unrelated genes because they are in different species
- [x] Paralogs separated by the earlier duplication
- [ ] Two transcript versions of the same gene

## 2. Two proteins share a domain and have unrelated flanking regions. Which alignment is best suited to find the shared segment?

mode: once

- [x] Local alignment, which can leave the flanks outside the aligned region
- [ ] Global alignment with a larger gap penalty, which makes the flanks disappear
- [ ] Global alignment with a smaller gap penalty, which aligns only the domain
- [ ] Either algorithm, since they must return the same span

## 3. A dynamic-programming cell can come from a diagonal score of 5 with a match worth +2, a score of 8 above with a gap costing 2, or a score of 4 to the left with the same gap cost. Which predecessor wins?

mode: once

- [ ] Above, giving 8
- [ ] Above, giving 6
- [ ] Left, giving 2
- [x] Diagonal, giving 7

## 4. A gap opening scores −7 and every additional residue in the same gap scores −1. What are the costs of one four-residue gap and two separate two-residue gaps?

mode: once

- [ ] −10 and −10
- [x] −10 and −16
- [ ] −11 and −18
- [ ] −16 and −10

## 5. Within each matrix family, which direction generally suits a comparison of more divergent proteins?

mode: once

- [x] A higher PAM number and a lower BLOSUM number
- [ ] A higher PAM number and a higher BLOSUM number
- [ ] A lower PAM number and a higher BLOSUM number
- [ ] A lower PAM number and a lower BLOSUM number

## 6. A residue pair appears in 12% of aligned pairs and has a 3% background expectation. What is its base-2 log-odds score, before scaling or rounding?

mode: once

- [ ] −2 bits
- [ ] 0 bits
- [ ] +4 bits
- [x] +2 bits

## 7. Six of 200 shuffled realignments tie or exceed the observed global alignment score. What does 6/200 describe?

mode: once

- [ ] The probability that the two proteins are unrelated
- [ ] The fraction of residue pairs that were identical
- [x] The fraction of shuffled alignments at least as high-scoring as the observed one
- [ ] The chance of finding at least one such hit in a database

## 8. A progressive guide tree pairs A with B and C with D. What does that tell the alignment algorithm?

mode: once

- [ ] Align A with C first, because they belong to different branches
- [x] Align A with B and C with D, then join the two aligned groups
- [ ] Align all four sequences in one exact multidimensional step
- [ ] Treat A and C as ancestors of B and D

## 9. A refinement trial splits an existing alignment into two groups and realigns them. The sum-of-pairs score rises from 176 to 178 under the same scoring rule. What happens next?

mode: once

- [x] Keep the new alignment and use it for the next trial
- [ ] Restore the original alignment because a higher score means more mismatches
- [ ] Keep the new alignment only if it has more columns
- [ ] Restart from the unaligned input sequences before trying another split

## 10. In a simple protein sequence logo, one column contains only K and an equally occupied column contains seven A and three G. Which stack is taller?

mode: once

- [ ] The A/G stack, because it contains two letters
- [x] The all-K stack, because its entropy is zero
- [ ] The stacks are equal, because both have ten residues
- [ ] The A/G stack, because its nonzero entropy increases information content
