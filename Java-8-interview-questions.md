https://www.javatpoint.com/java-string-to-date

Date conversion in java

for reference below is the sample code.

  **Date myDate = new Date();
    SimpleDateFormat sm = new SimpleDateFormat("MM-dd-yyyy");

    String strDate = sm.format(myDate);

    Date dt = sm.parse(strDate);
    System.out.println(strDate);**

https://www.quora.com/What-is-the-difference-between-format-and-parse-in-Java-date

You probably mean dateformat.parse() and dateformat.format().

dateformat.format() formats a java date object to a user readable string representation. 

If you have the string representation, you can use dateformat.parse() to get the Date object.

See following code for example

final Date originalDate = new Date(System.currentTimeMillis());    
final DateFormat df = new SimpleDateFormat("dd-MM-yy hh:mm:ss");
String stringFormattedDate = df.format(originalDate);    
Date parsedDateFromStringFormat = df.parse(stringFormattedDate);

