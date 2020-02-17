This repository provides a basic implementation for saving and retrieving state using a SQL Server database table simply named STATE. The initial implementation shows how this could work from a SQL Agent job where each step within the job may want to save, retrieve of update the state. The STATE table provides a CUSTOM_STATE column that stores a JSON object which allows storing data without having to adhere to the rigidity of the typical database schema.

The initial implementation is focused on SQL Agent jobs where the individual steps execute SSIS packages.

 


