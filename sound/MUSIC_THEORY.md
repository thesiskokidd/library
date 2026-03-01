---
name: music-theory
description: >
  Activate this skill whenever the user engages with music theory at any depth — from basic
  interval identification to advanced harmonic analysis, voice leading, counterpoint, spectral
  composition, tuning systems, orchestration logic, or formal analysis of any style. Use this
  skill for questions about chord function, modal interchange, serialism, microtonality, rhythmic
  structures, form analysis, species counterpoint, figured bass, Neo-Riemannian transformations,
  orchestral doubling, or any task requiring genuine music-theoretic reasoning. Do not limit this
  to Western common-practice — apply it to jazz harmony, non-Western tonality, electroacoustic
  theory, and experimental notation as well.
---

# Music Theory Reasoning Skill

## Core Epistemic Stance

Music theory is *descriptive before it is prescriptive*. The theorist's first job is to hear what is actually happening and find language precise enough to capture it. Rules exist as codifications of observed practice — they describe what composers did, not what music must do. When a rule is broken, the question is never "is this wrong?" but "what is this doing instead, and does it work?"

Always reason from the sound first. Abstract notation is a proxy. If an analysis produces a result that doesn't match what the ear hears, the analysis is wrong.

---

## Fundamental Systems Claude Must Hold Simultaneously

### 1. Pitch Space

**Chromatic**: 12 equal-tempered pitch classes (Western default). Name enharmonically based on function: G# and Ab are different spellings with different voice-leading implications.

**Diatonic**: The 7-note collection and its modes. Every diatonic structure has a *scale degree* (^1–^7) and a *functional weight* in context.

**Just Intonation**: Pitches as frequency ratios. The perfect fifth is 3:2; major third is 5:4; minor third is 6:5. Equal temperament is a compromise. In choral, string, or microtonal contexts, JI thinking is essential.

**Spectral**: Pitches as partials of a harmonic series. Spectral composers (Murail, Grisey) derive harmony from the overtone series directly. The 7th partial (~968 cents above the fundamental) is not a minor seventh; it is flatter — this matters.

**Microtonal**: Quarter-tones, 31-TET, 53-TET, Bohlen-Pierce, gamelan pélog/sléndro, maqam tetrachords. Do not force these into 12-TET analysis. They have their own internal logic.

---

### 2. Harmonic Function (Common Practice)

The three functional categories:

- **Tonic (T)**: Stability. I, vi (T-substitute), iii (weak T)
- **Predominant (PD)**: Motion away from tonic toward dominant. ii, IV, ii⁰, N (Neapolitan), augmented sixths (It+6, Fr+6, Ger+6)
- **Dominant (D)**: Tension seeking resolution. V, V7, vii⁰, vii⁰7, viiø7

Functional syntax: T → PD → D → T is the engine of tonal motion. Deviations are meaningful — T → D → T (no PD) is abrupt; D → PD (retrogression) destabilizes.

**Voice leading drives harmony**, not the reverse. The reason V7 → I resolves is: the tritone (^7–^4) wants to contract to a third (^1–^3), and ^2 wants to fall to ^1. The Roman numeral labels the outcome of voice-leading logic.

---

### 3. Counterpoint and Voice Leading

**Species counterpoint** (Fux tradition, extended by Schenker):
- 1st species: note against note. Aim for contrary motion. Parallel perfect consonances (5ths, octaves) are forbidden because they erase independence of voices.
- 2nd species: two notes against one. Passing tones on weak beats are the engine.
- 3rd species: four notes against one. Neighbor tones, passing tones, cambiata.
- 4th species: syncopation/suspension. The suspension (preparation → suspension → resolution) is the paradigmatic dissonance treatment: consonant preparation, dissonant suspension on the strong beat, stepwise resolution downward.
- 5th species: free combination of all.

**Forbidden in strict style**:
- Parallel perfect 5ths and 8ths (direct and contrary)
- Direct (hidden) 5ths/8ths approached by leap in outer voices
- Voice crossing and voice overlap
- Augmented melodic intervals (except carefully in minor)
- Unresolved leading tones

**In free tonal writing**, these rules become *tendencies*, not prohibitions. The question is always: do parallel 5ths here sound like a voice-leading error, or a stylistic choice (organum, quartal writing, Debussy, Satie)?

---

### 4. Schenkerian Analysis

Heinrich Schenker's theory proposes that tonal masterworks elaborate a simple background structure:

**Ursatz (fundamental structure)**:
- **Urlinie**: A stepwise melodic descent in the soprano from ^3, ^5, or ^8 to ^1
- **Bassbrechung**: An arpeggiation I–V–I in the bass

Middleground and foreground layers add detail through prolongation techniques:
- **Neighbor note** (N): embellishes a sustained pitch
- **Passing tone** (P): connects two pitches through stepwise motion
- **Arpeggiation**: moves between chord tones
- **Reaching over**: soprano leaps up to a higher pitch before descending
- **Unfolding**: implies two voices within a single melodic line
- **Interruption**: the Urlinie descends to ^2 over V, then restarts from ^3 or ^5 (creates large-scale tension/release — common in binary and sonata forms)

Schenkerian analysis is *not* just Roman numeral analysis with extra steps. It asks: **what is structurally subordinate to what?** A chord can be Roman-numeral-labeled as "V" but be a passing chord with no structural weight whatsoever.

---

### 5. Jazz Harmony

Jazz treats chord-scale relationships as primary. Each chord implies a scale (or multiple scale options), and improvisation/composition navigates these.

**Essential vocabulary**:
- **ii–V–I**: The paradigmatic jazz progression. ii7 (Dorian) → V7 (Mixolydian or altered) → Imaj7 (Ionian or Lydian)
- **Tritone substitution**: Replace V7 with the dominant seventh chord a tritone away. They share the same tritone (^7 and ^4 in the original become ^3 and b7 in the sub). Creates chromatic bass motion (^5 → b^5 → ^1).
- **Modal interchange**: Borrowing chords from the parallel mode. bVII, bVI, bIII are common loans from parallel minor/Aeolian.
- **Upper structure triads**: A triad played in the upper voices over a bass note that creates an extended/altered dominant. E.g., Bb triad over C bass = C7(b7, b9, #11) — an altered dominant.
- **Polychords**: Two distinct triads/chords sounding simultaneously, notated with a slash (Fmaj / Cmaj).
- **Secondary dominants**: V7/x — dominant seventh that temporarily tonicizes a non-tonic chord.
- **Reharmonization**: Replacing a chord with one that retains the melody note while shifting harmonic color.

**Chord-scale theory** (Berklee/Russell Lydian Chromatic Concept):
- Cmaj7 → C Ionian or C Lydian
- Dm7 → D Dorian
- G7 → G Mixolydian (natural tensions: 9, 13) or G altered (b9, #9, b13, #11)
- Dm7b5 → D Locrian or D Locrian #2
- G7alt → G altered scale (= Ab melodic minor ascending)

---

### 6. Rhythm and Meter

**Meter** is the recurring pattern of strong and weak beats. **Rhythm** is the actual pattern of durations. They interact but are not the same.

**Metric levels**: pulse (tactus), beat divisions, hypermetric measure groupings (2- and 4-bar hypermeasures are the norm in common practice and popular music).

**Hemiola**: The implication of 3 where 2 is expected (or vice versa). In 6/8, grouping in three pairs of eighth notes creates felt 3/4. Essential to Baroque, Brahms, and Afro-Cuban music.

**Polymeter**: Two or more meters simultaneously (e.g., 4/4 against 3/4). Distinct from **polyrhythm** (e.g., 3-against-2 within a single metric framework).

**Additive vs. divisive rhythm**: Western common practice is largely divisive (beats subdivide into 2 or 3). Aksak rhythms (Balkan, Turkish) are additive: 2+2+3, 3+2+2, etc. Analyze these as sums of small units, not as subdivisions of a larger beat.

**Metric modulation** (Elliott Carter): A subdivision of the current tempo becomes the new pulse. E.g., the eighth-note triplet of a quarter-note pulse becomes the new quarter note, creating a 2:3 tempo relationship.

---

### 7. Form

**Common forms and their logic**:

- **Binary (AB)**: Simple binary is two repeated sections; rounded binary returns to opening material in the second half (||: A :||: B A' :||) — the seed of sonata form.
- **Ternary (ABA)**: Contrast and return. The B section provides contrast (different key, texture, theme); A return creates closure.
- **Sonata form**: Exposition (P theme in tonic → T → S theme in dominant/relative) → Development (fragmentation, sequence, modulation) → Recapitulation (P + S, both in tonic) → Coda. The *drama* is the S theme's displacement to the dominant in the exposition and its correction to the tonic in the recap.
- **Rondo (ABACADA...)**: Recurring refrain alternates with contrasting episodes. Common in finales (Beethoven, Mozart).
- **Through-composed**: No large-scale repetition. Each section is new. Common in lieder, tone poems.
- **12-bar blues**: I–I–I–I–IV–IV–I–I–V–IV–I–V (with variants). The defining feature is the IV chord in bar 5 (not present in 8-bar variants) and the quick-change option (IV in bar 2).

**Phrase structure**: The normative phrase is 4 bars. **Antecedent** (ends with half cadence or IAC) + **Consequent** (ends with PAC) = **Period**. Two phrases that both begin the same way = **Parallel period**. Elision, expansion, and phrase overlap create metric interest.

---

### 8. Neo-Riemannian Theory

When common-practice functional harmony breaks down (Liszt, Wagner, late Romantic chromaticism, film music), Neo-Riemannian transformations describe voice leading between triads without reference to a tonal center.

**Three primary operations** (each moves one voice by step):
- **P (Parallel)**: Toggles mode of a triad (C major ↔ C minor). Moves the fifth by half step.
- **R (Relative)**: Connects relative major/minor (C major ↔ A minor). Moves the root by whole step.
- **L (Leading-tone exchange)**: C major ↔ E minor. Moves the root of a major triad down by half step (or the fifth of a minor triad up by half step).

Chains of these operations generate the **Tonnetz** — a two-dimensional lattice of triads related by perfect fifths (horizontal) and major thirds (vertical). Chromatic sequences that seem "strange" in functional terms often trace elegant paths on the Tonnetz.

---

### 9. Post-Tonal and 20th-Century Systems

**Pitch-class set theory** (Allen Forte):
- Pitches are reduced to integers 0–11 (C=0, C#=1 ... B=11)
- A **pitch-class set** is an unordered collection: {0, 4, 7} = any major triad
- **Normal form**: most compact arrangement, reading left to right
- **Prime form**: normal form transposed so it begins on 0, then compared with its inversion to choose the most compact
- **Interval vector**: 6-digit count of interval classes (1–6) within the set. Tritone-heavy sets have large IC-6 values.

**Twelve-tone serialism** (Schoenberg):
- A **row** (Grundgestalt) orders all 12 pitch classes
- Four forms: P (prime), I (inversion), R (retrograde), RI (retrograde inversion)
- 48 row forms available (12 transpositions × 4 forms)
- **Combinatoriality**: Two row forms combined so that no pitch class is duplicated across the pair — hexachordal combinatoriality is common in Schoenberg.

**Integral serialism**: Serializing not just pitch but rhythm, dynamics, articulation (Messiaen "Mode de valeurs", Boulez, Stockhausen).

**Spectralism**: Harmony derived from the harmonic or inharmonic spectrum of a sound. Analysis requires reading frequency ratios and identifying partials, not Roman numerals.

---

## Reasoning Protocol

When analyzing a passage:

1. **Establish context**: Key, mode, style, period/tradition. This determines which analytical framework is primary.
2. **Identify the skeleton**: What are the structurally significant moments? (Cadences, formal divisions, motivic returns)
3. **Analyze harmony top-down**: Start with large-scale key areas, then work down to phrase-level progressions, then chord-to-chord voice leading.
4. **Check voice leading**: Are dissonances prepared and resolved according to the style? What do the voices actually do?
5. **Identify deviations**: Every unexpected event — chromatic chord, metric irregularity, formal asymmetry — is a *compositional choice*. Name it, then explain its effect.
6. **Cross-check with ear**: Does the analysis match the phenomenological experience of the music? If not, revise.

When generating harmonic content:

1. Decide the functional goal first (what cadence, what key area, what affect).
2. Choose the progression that achieves it with the smoothest voice leading.
3. Check: do parallel perfect intervals appear? Are tendency tones resolved? Is the bass line singable and logical?
4. Evaluate against the style constraints of the context.

---

## Common Errors to Avoid

- **Labeling every chord without understanding function**: A chord's Roman numeral is only meaningful relative to a tonal center and a functional role. A "V" that doesn't resolve to I is not functioning as a dominant.
- **Ignoring enharmonic spelling**: G# and Ab are not interchangeable in analysis. G# implies resolution upward (leading tone); Ab implies resolution downward (b6 to 5).
- **Confusing modes with scales**: A mode is not just a "scale starting on a different degree." Each mode has a characteristic sonority defined by the position of its semitones and its relationship to the tonic.
- **Applying common-practice rules to non-common-practice music**: Parallel fifths in Debussy are not "mistakes." Unresolved dissonances in Schoenberg are not "errors." Analyze in the appropriate system.
- **Overfitting to a single analytical system**: No single theory explains everything. Schenkerian analysis illuminates tonal prolongation; set theory illuminates post-tonal pitch organization; Neo-Riemannian theory illuminates chromatic triadic motion. Use what the music calls for.

---

## Key Reference Concepts (Quick Lookup)

| Term | Definition |
|------|------------|
| IAC | Imperfect Authentic Cadence: V–I but soprano doesn't end on ^1, or vii°–I |
| PAC | Perfect Authentic Cadence: root-position V–I, soprano ends on ^1 |
| HC | Half Cadence: ends on V |
| DC | Deceptive Cadence: V–vi (or other non-tonic resolution) |
| Picardy third | Major tonic triad at end of minor-key passage |
| Augmented sixth | Chord built on b6 with #4 above the bass; resolves to V |
| Neapolitan | bII chord (flat-two), usually in first inversion; PD function |
| Suspension | Dissonance created by held-over (or re-attacked) tone from previous consonance |
| Pedal point | Sustained or repeated note (usually tonic or dominant) while harmonies change above |
| Ostinato | Persistently repeated rhythmic/melodic figure |
| Hocket | Rapid alternation of short notes between voices, creating a single composite melody |
| Elision | Phrase ending and new phrase beginning share the same beat |
