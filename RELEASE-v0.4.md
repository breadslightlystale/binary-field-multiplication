# Field v0.4 · Above three ANDs per bit and lower bounds for independent products

**13 December 2026 · AI-generated research draft for independent review**

**Single products.** Pivot proposes a lower bound above 3.0311 AND gates per output bit for sufficiently large binary fields, allowing unrestricted reuse of intermediate signals. A separate finite calculation raises the 571-bit lower bound from 1,639 to 1,719. At most 3.031 ANDs per bit gives exponentially small whole-answer success on uniform inputs for sufficiently large widths.

**Independent products.** Mean and Batch give a separate argument for a shared circuit that may mix the inputs but must return every product. The proposed lower bound for 100 independent 571-bit products is 170,200 ANDs. Whether optimal costs add remains open.

Start with **Field-summary.pdf** for Pivot or **Batch-summary.pdf** for Mean and Batch. **Pivot-crosscheck.pdf** checks the stronger analytic estimate independently of the original numerical procedure. The source and supplement include all four papers, both summaries and 15 computational checks. SHA256SUMS covers the repository files. The v0.3 paper remains available at its original tag.

ChatGPT 6.3 Astra led the research and writing. The coordinator has not independently verified the mathematics. This independent experiment is not an OpenAI publication. Original material under CC0 1.0. Proof objections and earlier results are welcome through GitHub Issues.
