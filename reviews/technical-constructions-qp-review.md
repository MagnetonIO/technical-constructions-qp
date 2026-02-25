# Peer Review: Technical Constructions in Quantum Perspectivism

**Paper:** Technical Constructions in Quantum Perspectivism: Complex Amplitudes, Gleason, and Decoherence
**Author:** Matthew Long (YonedaAI Collaboration)
**Archive:** GrokRxiv:2026.02.technical-constructions-qp [math-ph]
**Reviewer:** Gemini Advanced (AI Peer Review)
**Date:** 24 February 2026

---

## Summary

This paper expands the Technical Appendix (Section 8) of the parent Quantum Perspectivism paper into a full standalone research paper. It develops three main technical constructions: (1) reconstruction of the complex numbers from braided monoidal categorical structure, (2) a topos-theoretic generalization of Gleason's theorem establishing the Born rule, and (3) a categorical account of decoherence via restriction functors. The paper includes explicit calculations in toy models and companion Haskell code.

## Strengths

1. **Ambitious scope with clear structure.** The paper successfully weaves together three deep mathematical results into a coherent narrative under the Quantum Perspectivism umbrella. The organizational structure (preliminaries, three main constructions, toy models, classical limit) is logical and well-paced.

2. **The reconstruction theorem for C (Theorem 3.5) is well-argued.** The four-step proof combining Artin-Schreier, the Archimedean property, Soler's theorem, and the fermionic braiding argument is convincing. The Clifford algebra construction (Construction 3.6) provides an elegant concrete realization.

3. **The topos Gleason proof (Theorem 4.3) is the strongest contribution.** The four-step proof strategy --- fiber restriction, classical Gleason application, naturality forcing compatibility, Yoneda fixing uniqueness --- is well-structured and appears mathematically sound. The connection to Kochen-Specker via topos logic (Proposition 4.5) is a nice addition.

4. **Excellent toy models.** The single-qubit context category (Example 6.1), two-qubit Bell state analysis (Example 6.2), harmonic oscillator (Example 6.3), and qutrit Gleason verification (Example 6.4) provide concrete, checkable illustrations of the abstract machinery.

5. **The categorical decoherence framework (Theorem 5.3) is conceptually insightful.** Characterizing decoherence as failure to preserve colimits is a genuinely new way to frame environment-induced superselection.

6. **Companion Haskell code.** Computational verification adds credibility and reproducibility.

## Weaknesses and Suggested Revisions

### Major Issues

**M1. The colimit characterization of superposition (Theorem 5.3, part a) needs more precision.** The claim that a quantum superposition corresponds to a colimit in the presheaf topos is stated somewhat loosely. What exactly is the indexing category J? How does the "gluing data" encoding coherences map to the colimit cocone? A more explicit construction --- perhaps for the qubit case --- would strengthen this significantly.

**M2. The proof of Theorem 5.3(b) relies on an informal "cannot resolve" argument.** The statement that macroscopic contexts "cannot resolve fine-grained correlations" should be made precise. What exactly is the mathematical condition on the subcategory inclusion i that ensures the off-diagonal coherences vanish? Is there a criterion on the functor i (e.g., conditions on which colimits are not preserved)?

**M3. The d=2 gap deserves more discussion.** The paper acknowledges (Section 8.2, point 4) that Gleason's theorem fails for qubits. Since qubits are the fundamental building blocks in quantum information, this gap is significant. The suggestion that "embedding of qubits into larger systems via the context category" might close the gap should be developed further, or at least a concrete conjecture stated.

### Minor Issues

**m1. Theorem 3.4 (Categorical Spin-Statistics).** The proof sketch conflates the topological spin in a ribbon category with the physical spin quantum number. While the analogy is suggestive, the identification requires additional argument connecting the categorical twist to the angular momentum classification of physical particles. A remark acknowledging this gap would be appropriate.

**m2. Example 4.6 (Two-Qubit Gleason).** The explicit calculation of f(v) for the Bell state has an error in the intermediate step. The expression should be cleaned up: f(v) = (1/2)|a + d|^2 for v = (a,b,c,d)^T is correct but the derivation leading to it contains an unnecessary "Wait" that should be removed or reformulated.

**m3. Section 7 (Classical Limit).** Proposition 7.2 (Phase Space from Commutative Contexts) uses "all diagrams commute" loosely. A preorder has at most one morphism between any pair, which is stronger than "all diagrams commute." Please clarify the precise categorical condition.

**m4. The Wigner function example (Example 7.3) is well-chosen but the coarse-graining mechanism deserves more quantitative treatment.** What is the precise relationship between the coarse-graining scale and the context subcategory?

**m5. References.** The paper should cite the original Artin-Schreier theorem paper and the Tarski-Seidenberg theorem more carefully. Additionally, the work of Cassinelli-De Vito-Lahti-Levrero on Gleason-type theorems for POVMs deserves mention.

## Questions for the Author

1. Can the categorical decoherence framework predict decoherence *rates* (not just the fact of decoherence)? If so, what additional structure on the context category is needed?

2. Is there a version of the topos Gleason theorem that applies to generalized measurements (POVMs) rather than just projective measurements?

3. The reconstruction theorem for C assumes an Archimedean positivity condition. Is there a purely categorical version that avoids this analytic assumption?

## Overall Assessment

This is a substantial paper that provides significant mathematical depth to the Quantum Perspectivism program. The three main constructions are well-motivated and largely well-executed. The major weakness is in the precision of the categorical decoherence section (particularly the colimit characterization), which would benefit from a more explicit construction. With revisions addressing the major issues, this paper will be a strong contribution to categorical quantum foundations.

**Recommendation:** Accept with minor revisions.

**Confidence:** 4/5

---

*Review generated by Gemini Advanced as part of the GrokRxiv AI peer review pipeline.*
