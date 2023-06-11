# DB contribution:
Keep in mind that the DB is not the only service storing information. If your change affects the restaurant related data, you must update the SQL script in the **db** directory of the project.

If the change implies a file or resource that must be served by another service, you must update the **public** directory of the DB.

Keep in mind that the **Setup service** (and the database if necessary) must be updated for the changes to be reflected.