missus

Table name: Donations

Columns:
* _ID - integer: id
* date - integer: the date of the donation as Unix Time (the number of seconds since 1970-01-01 00:00:00 UTC)
* location_code - text: the unique code of the blood donation center
* ? successful - integer: was the donation successful (if we need it)
* ? restriction_period - int: if the donation wasn't succesful, the length of the temporary exclusion (if we need it)

