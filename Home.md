HDBC
====

Welcome to HDBC, Haskell Database Connectivity.

HDBC provides an abstraction layer between Haskell programs and SQL relational databases. This lets you write database code once, in Haskell, and have it work with any number of backend SQL databases (MySQL, Oracle, PostgreSQL, ODBC-compliant databases, etc.)

HDBC is modeled loosely on Perl's [DBI interface](http://search.cpan.org/~timb/DBI/DBI.pm), though it has also been influenced by Python's DB-API v2, JDBC in Java, and HSQL in Haskell.

HDBC is a from-scratch effort. It is not a reimplementation of HSQL, though its purpose is the same.

HDBC has [[many features|FeatureList]].

HDBC was originally written by [John Goerzen](http://www.complete.org/jgoerzen).  It is licensed under a BSD3 license.   


Starting Points
---------------

* [HDBC API Documentation](http://hackage.haskell.org/packages/archive/HDBC/latest/doc/html/Database-HDBC.html) starts here; the full reference is at the [HDBC Hackage page](http://hackage.haskell.org/package/HDBC)
* [[Known HDBC Database Backend Drivers|KnownDrivers]]
* [[Programs that use HDBC|HdbcUsers]] -- many with useful example code
* [[Frequently Asked Questions|FrequentlyAskedQuestions]] (FAQs) about HDBC
* [[Migrating from HDBC 1.0 to HDBC 1.1|MigrationFrom10]]
* [[What's New in HDBC 2.0|NewIn20]] - includes info on migrating from 1.1.6
* [[Real World Haskell - Chapter 21. Using Databases|http://book.realworldhaskell.org/read/using-databases.html]] - good introduction to HDBC

Downloads: Source and Binaries
------------------------------


* *Source downloads are available* from the [HDBC Hackage page](http://hackage.haskell.org/package/HDBC)
* The latest development trees are available via the [Github project page](http://github.com/hdbc/hdbc)
* You can find Debian packages from the [HDBC Debian Page](http://packages.debian.org/src:hdbc)
* RPMs and packages for many other Linux and BSD distributions are also included with your distribution.

Contributing to HDBC
--------------------

Contributions to HDBC are always welcome. If you'd like to send a patch, then please fork the git repository, and submit a pull request via github.

In addition, here are some notes for developers:

* [[Memory Management]]

Mailing List
------------

Questions and discussions about HDBC can be sent to the [haskell-cafe](http://haskell.org/mailman/listinfo/haskell-cafe). Gmane has made available excellent [archives](http://news.gmane.org/gmane.comp.lang.haskell.cafe) of this list as well.
