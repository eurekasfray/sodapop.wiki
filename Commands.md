### LOAD path

Load database from a file.

### DUMP

Save the database model to the file specified in `load`.

### SAVE

Alias of the `dump` command.

### DROP

Delete everything from the database.

### SET key value

Set the value of a key.

### GET key

Get the value of a key.

### GETALL

Return an array of all keys in the database.

### DEL key

> To be implemented.

Delete a key.

### APPEND key

Append a value to a key.

### EXISTS key [key]

Determine if key exists.

Return value:

- `true` if key exists.
- `false` if key doesn't exist.

### INCR key

Increment the integer value of a key by 1.

Return value:

- `true` on success.
- `false` on failure.

### INCRBY key increment

Increment the integer value of a key by the given amount.

### DECR key

### DECRBY key increment

### KEYS

> To be implemented, <br/>
> along with name change.

Find all keys matching the given pattern.

### MOVE key database

Move a key to another database.

### RENAME key newkey

Rename a key.

### TYPE key

Determine the type stored at a key.

