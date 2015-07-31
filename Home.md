## About American Housing Survey (AHS)

is a statistical survey funded by the United States Department of Housing and Urban Development (HUD) and conducted by the U.S. Census Bureau. It is the largest regular national housing sample survey in the United States and contains information on the number and characteristics of U.S. housing units as well as the households that occupy those units.

[Read more](http://en.wikipedia.org/wiki/American_Housing_Survey)

## Project Aim

To create MySQL database, with all data loaded from AHS source files. With corresponding indexes, so all AHS data can be easily accessible. 

## About data sources

Current project use National data to populating database. All data files downloaded directly from [AHS](http://www.census.gov/programs-surveys/ahs.html) resource.

To get the difference between National and Metropolitan data read [metodology](http://www.census.gov/programs-surveys/ahs/about/methodology.html), or this short quote:
> The national cases were used for regional- and national-level estimates, while the metropolitan cases were used for specific-area estimates.

## A Codebook

Since AHS has a lot of data, you can find it's description in [The Codebook](http://www.census.gov/content/dam/Census/programs-surveys/ahs/tech-documentation/AHS%20Codebook%201997%20and%20later.pdf)

This codebook describes tables, tables relationships and each table field from 1997 and later.

## Two types of documentation
Here you can find a brief description for developer, who going to be involved in this project and for user, who going to use results of this project.

* [Developer documentation](https://github.com/kiote/housing_survey/wiki/Developer-documentation)
* [User documentation](https://github.com/kiote/housing_survey/wiki/User-documentation)

## Development progress

You can follow development progress by reading [this files](https://github.com/kiote/housing_survey/tree/master/changes)

## Result

You can download AHS-data saved to MySQL tables [here](https://www.dropbox.com/s/2923219lwvllkep/dump.sql.zip?dl=0)

This archive contains data for 1997-2013 years for National surveys. You can load this data to MySQL. Read [User Documentation](https://github.com/kiote/housing_survey/wiki/User-documentation) for more information.