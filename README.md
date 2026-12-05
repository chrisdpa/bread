# The Morning Bread

Static editorial site for GitHub Pages. Enable Pages in Settings → Pages → Deploy from a branch → main → / (root).

Publish an edition by adding editions/YYYY-MM-DD.json with date, subtitle and stories (category, title, optional dek, paragraphs array, sources array of {label,url}, optional kind: bin). Add its date to editions/index.json as {"date":"YYYY-MM-DD"}, newest first. The final Bread Bin item must clearly distinguish speculation from verified reporting. No build dependencies.
