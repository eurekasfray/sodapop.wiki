### LOAD path

Load database from a file.

---

### DUMP

Save the database model to the file specified in `load`.

---

### SAVE

Alias of the `dump` command.

---

### DROP

Delete everything from the database.

---

### DBLEN

Get the number of keys in a database.

---

### SET key value

Set the value of a key.

---

### GET key

Get the value of a key.

---

### GETALL

Get all the keys and values in the database.

---

### DEL key

Delete a key. <br/>

> To be implemented. <br/>

---

### APPEND key value

Append a value to a key.

---

### INCR key

Increment the integer value of a key by 1.

Return value:

- `true` on success.
- `false` on failure.

---

### INCRBY key increment

Increment the integer value of a key by the given amount.

---

### DECR key

Decrement the integer value of a key by 1.

---

### DECRBY key increment
Decrement the integer value of a key by the given amount.

---

### EXISTS key

Determine if key exists.

Return value:

- `true` if key exists.
- `false` if key doesn't exist.

---

### KEYSMATCH pattern

Find all keys matching the given pattern.

> To be implemented, <br/>
> along with name change.

---

### VALSMATCH pattern

Find all values matching the given pattern.

> To be implemented, <br/>
> along with name change.

---

### MOVE key database

Move a key to another database.

---

### RENAME key newkey

Rename a key.

---

### TYPE key

Determine the type stored at a key.

---

### DSET key pairs[]

Set multiple fields to multiple values in a dictionary.

---

### DGET key field

Return the value for a field in a dictionary.

---

### DGETALL key

Get all the fields and values in a dictionary.

---

### DDEL key

Delete a field and value in a dictionary.

---

### DKEYS key

Get all fields in a dictionary.

---

### DVALS key

Get all values in a dictionary.

---

### DEXISTS key field

Determine if field exists in a dictionary.

---

### DLEN key

Get the number of fields in a dictionary.

> To be implemented.