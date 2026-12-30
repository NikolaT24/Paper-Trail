# Reviewing retrieval and evidence

- Keep the public award benchmark in `benchmark/` separate from the six synthetic invoice documents in `src/evidence/`. The twelve invoice cases check regressions on one order.
- Fit the reranker on training data and select the margin on validation data. Keep held-out results, failures and data attribution reproducible. Leave archives, prediction traces and local databases untracked.
- Filter by cutoff and omissions before ranking. Check order, line and shipment before citing a document. Test abstention when a required source is missing. Keep English and German conclusions consistent.
- Use Node.js 24.3+ for `npm test` and `npm run demo`. Run `npm run test:python` for the reference fixtures. For the retrieval suite use Python 3.12 with `benchmark/requirements.txt` and run `python -B -m unittest discover -s benchmark`. The tests need neither the registry download nor an external model.
