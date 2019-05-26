# Welcome to the reko wiki!

### DB Schema
<img src="https://user-images.githubusercontent.com/44790691/58376331-2163e800-7f69-11e9-8165-dc41d56de75b.png" alt="db-schema-reko" width="600">

## Naming
- `asker`: **receives** the reko from the `teller`!
- `teller`: **gives** the reko to the `asker`! 
- **reko inbox**: the dashboard where all your rekos live

### User Types
- `User` (asker)
  - has a full reko account (needs to log in)
  - has a `token` which generates a custom URL that he can send to friends so they can populate his **reko inbox**
  - the token-url is not protected by any means, its just a GET request. But its not guessable (secure hash)
- `Friend` (teller) 
  - has no reko account (yet). 
  - has to put in his/her name to leave rekos (stored as `teller_name`)

### API calls Itunes
|Model|Itunes API route||
|---|---|---|
|Movie|||
|Documentary|||
|Serie|||
|Podcast|||
|Audiobook|||