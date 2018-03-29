# Release Procedure

* Create minified JavaScript for download:
    ```console
    user@host:~/dev/eider-js$ npm run minify
    user@host:~/dev/eider-js$ mv eider-rpc.min.js ../eider-doc/
    ```
* Increment `version` in `conf.py`
* Make sure docs build with `make html && xdg-open _build/html/index.html`
* Commit locally
* Push to GitHub
* Verify release at http://eider.readthedocs.io/
* Create new release and tag at https://github.com/eider-rpc/eider-doc/releases
