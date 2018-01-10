missus

Table name: Donations

Columns:
* _ID - integer: id
* date - integer: the date of the donation as Unix Time (the number of seconds since 1970-01-01 00:00:00 UTC)
* center_id - integer: the id of the blood donation center
* ? successful - integer: was the donation successful (if we need it)
* ? restriction_period - int: if the donation wasn't succesful, the length of the temporary exclusion (if we need it)

(* name - text: the name of the blood donation center
* address - text: the address of the blood donation center
* ? latitude - real: the latitude of the blood donation center (if we need it)
* ? longitude - real: the longitude of the blood donation center (if we need it))