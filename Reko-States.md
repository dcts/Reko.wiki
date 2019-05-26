# Reko States
- The model `Reko` has an integer field called `state`, which can have 3 different values:
  - **`open`** (default)
  - **`rejected`**
  - **`consumed`**
- in the database, `state` is encoded as an integer mapped to the three values provided. The encoding is as follows (`0: open`, `1: rejected`, `2: consumed`)
- the default value is 0 (= open)
- in the ruby world, Active Record provides us with methods that enhance readibility of the code. (see code snippet below)
- more info [here](https://edgeapi.rubyonrails.org/classes/ActiveRecord/Enum.html)


```
# reko.status = 0
conversation.active!
conversation.active? # => true
conversation.status  # => "active"

# conversation.update! status: 1
conversation.archived!
conversation.archived? # => true
conversation.status    # => "archived"

# conversation.status = 1
conversation.status = "archived"

conversation.status = nil
conversation.status.nil? # => true
conversation.status      # => nil
```