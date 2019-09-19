# ID Cards

This is a bit of a crossover with the R2 Builders MOT site, in that the RFID badges are part of the membership and PLI cover. However, as the RFID part is used here, this is where it will be documented.

## Format
The RFID tags are NDEF formatted MIFARE Classic 1k tags. There are four NDEF blocks, which are:

* Record 0 - Club name. This is just a short description for the club. 
* Record 1 - Club URL. Website URL for the club
* Record 2 - Droid and Driver details.
* Record 3 - PLI Status link. This is the same as the link included in the QR code

The important one for the driving course is Record 2, with the droid and driver details. This is formatted as:

```
droid_name
droid_uid
member_name
member_uid
```

This is read in by the RFID reader to send the UIDs to the main hub. 

All four records must be there to show it is a valid RFID tag

## Writing
There is a program in this repository with the code to program cards up. This uses a PN532 RFID reader/writer board, and an Arudino Mega (or something else with a decent amount of memory). Instructions for building and uploading the code are in the top of the sketch.

Once the hardware is ready, open up a serial console and you can paste in the CSV of the card you are trying to write. To get a dump of this data you can run the following SQL on the MOT site database. (single click option coming soon)

```
SELECT droids.name, droids.droid_uid, 
    CONCAT(members.forename, " ", members.surname), members.member_uid, members.badge_id 
    FROM droids, members where droids.member_uid = members.member_uid 
    ORDER BY members.surname;
```

This will get a list of all members, ordered by surname. 