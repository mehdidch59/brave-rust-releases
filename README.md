# Brave Rust releases

Signed Windows installers for Brave Rust, and the `latest.json` manifest its
built-in updater reads. There is no source code here.

Each release holds the installer, its `.sig` file and `latest.json`. The app
fetches:

    https://github.com/mehdidch59/brave-rust-releases/releases/latest/download/latest.json

and installs a newer version only after the user agrees and only if the
package's minisign signature matches the public key built into the app.
