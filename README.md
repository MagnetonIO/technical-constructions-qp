# Technical Constructions in Quantum Perspectivism: Complex Amplitudes, Gleason, and Decoherence

**[math-ph]** | GrokRxiv:2026.02 | Peer Reviewed

Part of the **Quantum Perspectivism** paper series by the [YonedaAI Research Collective](https://yonedaai.com).

## Abstract

This paper presents the detailed technical constructions that underpin the Quantum Perspectivism program, providing rigorous mathematical derivations for three key results. First, we reconstruct the field of complex numbers from the braided monoidal structure of the category of physical contexts, showing that the appearance of complex amplitudes in quantum mechanics is not an arbitrary choice but a structural necessity imposed by the coherence conditions of the monoidal braiding. Second, we formulate and prove a version of Gleason's theorem within the presheaf topos, establishing that the only consistent probability measures on the lattice of subobjects in the physical topos are those given by the Born rule, thereby providing an independent derivation of quantum probabilities from within the categorical framework. Third, we give a categorical account of decoherence as coarse-graining of contexts: the emergence of classical behavior is explained by the restriction of the relational profile to a sub-category of contexts that admit a classical description, without invoking any ad hoc decoherence mechanism.

## Repository Structure

```
papers/          # LaTeX source + compiled PDF
reviews/         # Gemini peer review
sources/         # Source section from parent paper
src/technical-constructions-qp/  # Haskell formalization
images/          # Cover image
posts/           # Social media post
docs/            # GitHub Pages landing
```

## Building

### Paper
```bash
cd papers && pdflatex -interaction=nonstopmode technical-constructions-qp.tex && pdflatex -interaction=nonstopmode technical-constructions-qp.tex
```

### Haskell Code
```bash
cd src/technical-constructions-qp && ghc -o main Main.hs && ./main
```

## Series

This paper is part of **Series 2 — Quantum Perspectivism**, expanding each section of *Quantum Perspectivism as the Foundation of Physics: The Yoneda Constraint and the Relational Structure of Reality* into a standalone research paper.

- Section 8 (Appendix): Technical Constructions
- Parent project: [MagnetonIO/yoneda-ai](https://github.com/MagnetonIO/yoneda-ai)
- Full site: [yonedaai.com](https://yonedaai.com)

## Author

**Matthew Long**
The YonedaAI Collaboration · YonedaAI Research Collective
Chicago, IL
matthew@yonedaai.com · [yonedaai.com](https://yonedaai.com)

## License

All rights reserved. For academic use and citation, please contact the author.
