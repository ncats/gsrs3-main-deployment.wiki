[target audience: system administrators]
# PostGreSQL requires custom 'dialect' setting
Background: one of the goals of the GSRS project is to support a variety of relational database systems.  Sometimes, an RDBMS requires a specific setting to run correctly.

One such example is PostGreSQL with GSRS 3.0.


In order for GSRS 3.0 to run correctly, a small configuration setting is required.  Within application.conf, add this line
`	spring.jpa.database-platform = gsrs.repository.sql.dialect.GSRSPostgreSQLDialectCustom`

This directs the Spring Boot framework to use the GSRSPostgreSQLDialectCustom class our team  created to map large text and binary fields correctly to the database.

The position of the line within the file is pretty much up to you. (As long as it follows any 'include' directives and does not break up any multi-line structures.)
