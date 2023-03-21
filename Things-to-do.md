
## Bugs
* the 'code' field doesn't work for multiple on a single block right now.
* the 'code' field doesn't work if you reload directly to the editor.
* dragging and dropping a block sometimes adds it in the wrong order.

## Features
* add "page publish status" dropdown to page settings, which mutates `published_at`
* add open graph social data to prodigy-page
  - make the social graph stuff a configurable option that renders into the head
* row columns need to have different percentages
* move the 'access_email' concept into the service provider, instead of config.
* move field and block registration into service provider

## Tests
* test install process
* test redirects
* test backups

## Docs
* update docs