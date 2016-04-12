**LOAD path** <br/>
Load database from a file.

---

**DUMP** <br/>
Save the database model to the file specified in `load`.

---

**SAVE** <br/>
Alias of the `dump` command.

---

**DROP** <br/>
Delete everything from the database.

---

**INCR key** <br/>
Increment the integer value of a key by 1.

Return value:

- `true` on success.
- `false` on failure.

---

**DBLEN** <br/>
Get the number of keys in a database.

---

**SET key value** <br/>
Set the value of a key.

**GET key** <br/>
Get the value of a key.

**GETALL** <br/>
Get all the keys and values in the database.

**DEL key** <br/>
Delete a key.

> To be implemented.

**APPEND key value** <br/>
Append a value to a key.

**INCRBY key increment** <br/>
Increment the integer value of a key by the given amount.

**DECR key** <br/>
Decrement the integer value of a key by 1.

**DECRBY key increment** <br/>
Decrement the integer value of a key by the given amount.

**EXISTS key** <br/>
Determine if key exists.

Return value:

- `true` if key exists.
- `false` if key doesn't exist.

**KEYSMATCH pattern** <br/>
Find all keys matching the given pattern.

> To be implemented, <br/>
> along with name change.

**VALSMATCH pattern( <br/>
Find all values matching the given pattern.

> To be implemented, <br/>
> along with name change.

**MOVE key database** <br/>
Move a key to another database.

**RENAME key newkey** <br/>
Rename a key.

**TYPE key** <br/>
Determine the type stored at a key.

**DSET key pairs[]** <br/>
Add one or more key-value pairs to a dictionary.

**DGET key field** <br/>
Return the value for a field in a dictionary.

**DGETALL key** <br/>
Get all the fields and values in a dictionary.

**DDEL key** <br/>
Delete a field and value in a dictionary.

**DKEYS key** <br/>
Get all fields in a dictionary.

**DVALS key** <br/>
Get all values in a dictionary.

**DEXISTS key field** <br/>
Determine if field exists in a dictionary.

**DLEN key** <br/>
Get the number of fields in a dictionary.

> To be implemented.