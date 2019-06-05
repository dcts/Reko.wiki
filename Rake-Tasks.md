### Custom Rake Tasks
```bash
noglob rails user:reset[1] # delete all rekos of a given user 
noglob rails user:fill_empty_avatars # all users with no image_url get a random avatar
noblog rails user:reassign_random_avatars # reassigns all avatars of all users
```

### rake recap lecture
``` 
# SEE ALL TASKS
rake -T

# SEE ALL TASKS OF A GIVEN NAMESPACE
rake -T | grep user
```