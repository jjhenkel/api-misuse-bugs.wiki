## Deciding on a format for our metadata

Here's what we have so far: 

```yaml
name: Some bug name
kind: Missing Return Value Check (Call Pair / Param Check)
repositry: https://github.com/someuser/linux
exists_at: 
  hash: fd7cd061adcf5f7503515ba52b6a724642a839c8
  filename: drivers/acpi/sysfs.c
  procedure: acpi_sysfs_init
  line: 880
fixed_at: bc1e49df345cf9be38ba29ead45a12f86ceb5fe2
description: missing kobject_create_and_add() check
```

Feel free to add your ideas for labeling/extra fields somewhere on this wiki. Once we have a decently stable format we can start taking bugs from the spreadsheet and encoding them as metadata files.


