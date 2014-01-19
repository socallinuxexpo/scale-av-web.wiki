### Ideas

The radios are [BaoFeng UV-5R radios](http://www.amazon.com/BaoFeng-UV-5R-136-174-400-480-Dual-Band/dp/B007H4VT7A). 

The simplest thing to do is have a dedicated person sign in and out the radios, perhaps logging on a sign-in sheet.

Another idea was to use QR codes linked to a web application.  Issues with this idea include there not being enough room for a QR code on the radio, we really do want a checkpoint to verify checkin and checkout of the radios, and we may not have the time to write and debug the web applications and/or process.

Another idea is to use RFID.  The RFID is just a dot and are fairly cheap.  @jbermudes and @tuxlab both have RFID readers.  We would have to write the software to read the RFID.  

There should be room to put a regular barcode on both the radio and the charging station, to give us both a human and machine-readable way of identifying the hardware.  We could then write a simple locally hosted application to read in a barcode and update a record in a database. If we could be linked to the SCALE volunteer database, we could just enter the person's badge number and pull up their name and add it to the database record.  Depending on whether we want an audit trail, we could keep track of all the people who have ever checked out the radio.

If we can manage it, it would be nice to support both RFID and regular barcodes, so we could use either method.  RFID would be nice if we had to scan a whole box of radios.