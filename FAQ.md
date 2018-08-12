### Issue
```
Error: EACCES: permission denied, open '/Users/$(whoami)/.babel.json'
```

### Solution
```
sudo chown $(whoami):staff /Users/$(whoami)/.babel.json
```

***
