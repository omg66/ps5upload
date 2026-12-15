# ps5upload, with our changes

A fork of [phantomptr/ps5upload](https://github.com/phantomptr/ps5upload). This branch only holds
the workflow that builds the image: the newest upstream release with the `save-data-search` branch
([PR 1245](https://github.com/phantomptr/ps5upload/pull/1245)) merged on top.

- Image: `ghcr.io/omg66/ps5upload-engine-webui:<release>-saves.<commit>` (also `:latest`), amd64
- Checked daily; it only builds when the release or the branch changed.
- If a run fails on a merge conflict: merge upstream `main` into `save-data-search` and push.
