<!-- Guidelines for contributing to SCDB -->

First and foremost: Thank you for choosing to contribute to the development of the SCDB package!
In order to most effectively include your changes in the package, please read through this document to better understand what the package does, how to write your code and, finally, how to submit your contribution.


## The Purpose of the SCDB Package

When designing the SCDB package, we put a lot of emphasis on user-friendliness.
This means that while there may be many performance improvements and various exploitable database quirks, as this carries the risk of unnecessarily complicating usability for the intended user, whose experience in maintaining a database may be very limited.

In order to more easily guide the user in using the package, make sure that your functions are well documented.
Make sure to read the [coding standard for diseasy](https://github.com/ssi-dk/diseasy/wiki/Diseasy-coding-standard), another package maintained by us.

<!-- Purpose of the SCDB package

* Enable user-friendly access and maintenance of data over time
* User: Not necessarily familiar with data warehousing concepts

-->

<!-- Installing and preparing for development

* Always test on RSQLite (installed with `dependencies = TRUE`)
* Test on Postgres if possible to avoid debugging CI tests

-->

<!-- Workflow:

* GitHub flow,
* Feature branches -> pull requests
* Please use issue/PR templates (we're working on expanding)

-->

<!-- Coding standard: Diseasy coding and documentation standards -->

Thanks for making it this far!

Best regards,<br/>
The SCDB team