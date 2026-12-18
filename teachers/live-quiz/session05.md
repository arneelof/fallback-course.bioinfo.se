<!-- hand-written: ten questions for the final ten minutes of Session 5.
     The revision title keeps earlier quizzes and their recorded responses separate.
     scripts/pick_live_quizzes.py leaves hand-written files alone. -->

# Session 5: Advanced Database Search and Profile Methods (2027 review)

## 1. A three-residue BLAST hit starts at (query 8, target 14). Which second hit is on the same diagonal, within 20 residues, and does not overlap it?

mode: once

- [ ] (10, 16)
- [ ] (15, 20)
- [x] (15, 21)
- [ ] (31, 37)

## 2. A BLAST alignment has an E-value of 2. What does the 2 mean?

mode: once

- [x] We expect two chance alignments at least this good in a search of this size
- [ ] Exactly two database sequences are homologous to the query
- [ ] There is a 2% chance that the alignment arose by chance
- [ ] The alignment scored two bits above the reporting threshold

## 3. You run 500 MMseqs2 queries against the same protein database. What can the saved database index tell you for each word?

mode: once

- [ ] Which query positions have the highest substitution scores
- [ ] Which targets pass the final E-value threshold
- [ ] Which gaps give the best alignment for each query
- [x] Which targets contain the word and where it occurs

## 4. PSI-BLAST finds a distant relative in round two, even though the database is unchanged. What guides the second search?

mode: once

- [ ] The sequence of the single best hit from round one
- [x] A PSSM built from the aligned regions of included hits
- [ ] A new BLOSUM matrix used at every position
- [ ] A consensus sequence scored by the original substitution matrix

## 5. At one PSSM position, A has frequency 12% and W has frequency 8%. Their background frequencies are 6% and 2%. Which residue gets the higher log-odds score?

mode: once

- [ ] A, because 12% exceeds 8%
- [x] W, because its frequency is four times its background frequency
- [ ] They tie, because both exceed background by six percentage points
- [ ] They tie, because both scores are positive

## 6. An alignment column lacks W, but W occurs in the background. What does adding one pseudocount for every amino acid guarantee for W in the PSSM?

mode: once

- [ ] The same score as every other amino acid
- [ ] A score of exactly zero
- [ ] A positive score at this position
- [x] A finite score at this position

## 7. How many amino acids does the profile HMM path Begin → M₁ → I₁ → I₁ → D₂ → M₃ → End emit?

mode: once

- [ ] Two
- [ ] Three
- [x] Four
- [ ] Five

## 8. Six of ten training paths visit M₄. Of these six, four emit G and three move on to M₅. What is the raw probability of emitting G at M₄?

mode: once

- [x] 4/6
- [ ] 4/10
- [ ] 3/6
- [ ] 3/10

## 9. Two partial paths reach the same HMM state after reading the same query prefix. Their probabilities are 0.06 and 0.04. What does Viterbi keep in this cell?

mode: once

- [ ] 0.10, the sum
- [ ] 0.05, the mean
- [ ] 0.0024, the product
- [x] 0.06, the larger probability

## 10. The effect of a substitution at site 8 depends on the residue at site 60. A change at site 32 alters this interaction. What does this illustrate?

mode: once

- [x] A three-way interaction among sites 8, 32 and 60
- [ ] Three independent preferences in a PSSM
- [ ] A fixed pairwise interaction between sites 8 and 60
- [ ] A transition between adjacent profile HMM states
