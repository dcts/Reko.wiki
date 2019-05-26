# Welcome to the reko wiki!

# Reko Vocabulary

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

GO TO:
- [DB Schema](https://github.com/dcts/reko/wiki/DB-Schema)
- [API Call](https://github.com/dcts/reko/wiki/API-Call)
- [Usefull Resources](https://github.com/dcts/reko/wiki/Usefull-Resources)

