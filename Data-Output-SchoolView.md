The [SGP Package](http://www.sgp.io) supports output of data that is used by the SchoolView visualization software.
Nevada currently uses the SchoolView visualizations to communicate results from the Nevada Growth Model to stakeholders
statewide. The SchoolView visualizations utilize more data than are exported from the [SGP Package](http://www.sgp.io) alone.
This page details the process by which data is produced and which data files are produced by the [SGP Package](http://www.sgp.io)
and which are derived from data provided by the Nevada Department of Education.

The contents of all data sets utilized by the SchoolView interactive visualization tool follow from the individual student records
provided by the Nevada Department of Education for SGP analysis. From that individual, a total of 15 tables are required to be created/updated each year for SchoolView interactive visualization tool:

The following 12 tables are produced using the ```outputSGP``` command from the [SGP Package](http://www.sgp.io) using the ```output.type="SchoolView"``` option.

1. __STUDENT_GROWTH__
2. __DISTRICT__
5. __DISTRICT_ETHNICITY__
4. __DISTRICT_GRADE__
5. __DISTRICT_GRADE_ETHNICITY__
6. __DISTRICT_GRADE_STUDENTGROUP__
7. __DISTRICT_STUDENTGROUP__
8. __SCHOOL__
9. __SCHOOL_ETHNICITY__
10. __SCHOOL_GRADE__
11. __SCHOOL_STUDENTGROUP__
12. __KEY_VALUE_LOOKUP__

In addition, 5 tables are produced using Nevada Department of Education data that contain meta-data associated with the Schools,
Districts, and the state education system.

1. __SCHOOL_DATA__
2. __SCHOOL_DATA_ANNUAL__
3. __DISTRICT_DATA__
4. __DISTRICT_DATA_ANNUAL__
5. __KEY_VALUE_LOOKUP__

NOTE: The __KEY_VALUE_LOOKUP__ table combined data exported from both the [SGP Package](http://www.sgp.io) as well as meta-data
needed for the application to function. In most years, data needed for the last 5 tables involves minor modification of data used
in prior years.
