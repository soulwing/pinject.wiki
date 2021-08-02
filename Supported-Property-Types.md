
The extension has built-in support for injecting property values into injection points with any of the following types:

* `java.lang.String`
* All Java primitives (e.g. `int`), and associated wrapper types
* All enumeration types
* `java.util.Calendar` and `java.util.Date` (along with its SQL subtypes) -- the default format is the full ISO 8601 format with time zone, but you can use any pattern supported by `java.util.SimpleDateFormat` by configuring the `org.soulwing.cdi.properties.converters.DatePropertyConverter.pattern` property.
* `java.io.File`
* `java.net.URL` -- in addition to supporting the standard schemes such as `http:` and `file:`, also includes support for the `classpath:` pseudo-scheme inspired by the Spring Framework
* `java.net.URI`
* `java.time.Duration` -- allows a time interval to be specified using the ISO duration format (e.g. PT5M).
* `javax.mail.InternetAddress` -- optional; you must include JavaMail on your classpath
* `javax.ejb.ScheduleExpression` -- optional; supported in Java EE 6+ containers or by including the EJB 3.1 API on your classpath; allows the use of the the same expressions used by the Quartz [CronExpression](http://www.quartzscheduler.org/api/2.2.1/org/quartz/CronExpression.html) class.

Pinject is easily extended to support other value types by writing a [Custom Converter](Extending-Pinject#custom-converters).
