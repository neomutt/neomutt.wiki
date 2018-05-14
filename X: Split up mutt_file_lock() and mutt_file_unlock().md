- **Completed** [issue](https://github.com/neomutt/neomutt/issues/1147) [pull](https://github.com/neomutt/neomutt/issues/1157)

## Description

NeoMutt has two file-locking systems:  fcntl()  and  flock() .
It's not recommended to use both at once.

### Part 1: Split  mutt_file_lock()  into two functions

There's very little overlap between the two locking mechanisms, so create two versions of  mutt_file_lock() .
Put a  #ifdef  block around each one.

### Part 2: Split  mutt_file_unlock()  into two functions

Same as part 1 for  mutt_file_unlock()

### Part 3: Disallow building with both options

Change  configure.autosetup  to only allow one locking system, which defaults to  fcntl() , e.g.

```
./configure --locking=[flock|fcntl]
```

This means changing  auto.def .  There are already examples of this sort of option which can be cut'n'pasted.

