# Website of La otra mitad

Landing, privacy policy and support of the game, at <https://laotramitad.magikconsulting.es>. Plain files in `public`.

The original lives in `web/` of the private repository of the game. `tools/publish_web.sh` copies it to the public
repository `laotramitad-web`, which Coolify builds with the `Dockerfile` on port 80. The app links to `/privacidad/`, so
that address cannot change.
