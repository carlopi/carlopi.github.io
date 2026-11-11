# carlopi.github.io

`.well-known/duckdb-extension-repo.json` tells DuckDB where this host's extension repository lives and which key
signs its extensions, so that `CREATE EXTENSION REPOSITORY carlopi.github.io;` works without a prefix.

`.nojekyll` makes GitHub Pages serve the `.well-known` directory.
