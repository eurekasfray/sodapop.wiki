### LOAD path

Load database from a file.

---

### DUMP

Save the database model to the file specified in `load`.

---

### DROP

Delete everything from the database.

---

### SET key value

Set the value of a key.

---

### APPEND key value

Append a value to a key.

---

### GET key

Get the value of a key.

---

### GETALL

Get all the keys and values in a database.

---

### KEYS

Get all the keys in a database.

---

### REM key

Delete a key.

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

### DSET key pairs[]

Set multiple fields to multiple values in a dictionary.

---

### DGET key field

Return the value for a field in a dictionary.

---

### DGETALL key

Get all the fields and values in a dictionary.

---

### DREM key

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