## Stored resources accounting bounded context

### Resource
**Resource** is an *entity* representing any binary resource is stored in the cloud storage.

### File
**File** is an *entity* representing any physical binary file is represented by **resource** and stored in the cloud filesystem.

### File uploading
**File uploading** is an *entity* representing the file uploading trying fact rather than **file** represented only successfully uploaded resource. **File uploading** binds **Resource** and **File** and contains details about the file uploading process.
