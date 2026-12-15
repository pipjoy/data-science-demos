# E-commerce data exercises and portfolio evidence

**Johaina Chávez** · [Professional portfolio](https://ceachelab.com/johaina) · [LinkedIn](https://www.linkedin.com/in/johaina-chavez-b03b53222/) · chavezjohaina@gmail.com

## Start with the documented case

[Catalogue quality: 18,680 supplier offers](https://ceachelab.com/casos/catalogo-datos) explains a real operational question from Cyclon, the unit of analysis, the frozen 11 December 2026 snapshot, nine SQL queries and twelve metrics cross-checked with Python. It distinguishes unknown quantities from zero, historical offers from current offers, and candidate matches from verified product identity.

The study was prepared with AI assistance and verified by execution. It is descriptive analysis, not a validated matching model or a measurement of revenue, savings or production ML performance. Supplier-level commercial information remains private. The public page presents aggregate results and an explanatory SQL fragment.

[Despachito](https://ceachelab.com/casos/despachito) documents an operational workflow and digital checks. [Zainap](https://ceachelab.com/zainap) explains the product and supplier-offer model.

## Status of the historical notebooks

The notebooks below are **illustrative, unfinished exercises**. They are not evidence of deployed systems or measured business outcomes. No code cell in the versions reviewed on 15 December 2026 had a saved execution count or execution output.

| Notebook | What is included | What remains unverified |
| --- | --- | --- |
| 01_csv_header_normalization_ml.ipynb | Nine hand-written mappings in three classes and draft SetFit training code | Execution, dependency compatibility, an independent evaluation set, accuracy and deployment |
| 02_product_image_processing_pipeline.ipynb | Example image-search, background-removal and formatting code | An end-to-end run, image rights and source availability, quality criteria, hardware benchmarks and deployment |
| 03_ecommerce_data_analysis.ipynb | Exploratory analysis code over 1,000 randomly generated rows | A clean executed run; these synthetic rows do not establish real market behaviour, conversion lift or financial impact |

The earlier claims of 87% production accuracy, 500 images/minute, 40 hours/week saved and USD 600,000 annual impact have been withdrawn from these portfolio exercises because their measurement evidence is not included or verified here. Do not cite them as professional results.

The ML draft also needs code review before running: nine examples with a 20% stratified test cannot allocate all three classes to the test set, and the model-head inspection and trainer inputs need checking against a pinned SetFit version.

## Reproducibility requirements before promoting an exercise to a case

1. Pin dependencies and provide a documented clean run.
2. State the provenance, licence and unit of analysis of each dataset.
3. Separate illustrative/synthetic data from operational observations.
4. Compare a simple baseline with any added model using a held-out evaluation.
5. Publish measured outputs, error analysis and limits; record performance and commercial impact only when actually measured.

These requirements are work to complete, not results already achieved. The current documented business and data cases are linked above.
