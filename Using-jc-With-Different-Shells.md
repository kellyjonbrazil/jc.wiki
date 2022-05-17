# Bash
You will typically use JSON filter utilities like `jq`, `jello`, `jp`, etc. to work with JSON output in Bash.
```
$ date | jc --date | jq -r .iso
2022-05-17T15:37:51

$ jc date | jello _.epoch
1652827071
```

# NGS

# Powershell

# cmd.exe (Windows)
```
C:> dir | jc --dir
[{"date":"03/24/2021","time":"03:15 PM","dir":true,"size":null,"filename":".","parent":"C:\\Program Files\\Internet Explorer","epoch":1616624100},{"date":"03/24/2021","time":"03:15 PM","dir":true,"size":null,"filename":"..","parent":"C:\\Program Files\\Internet Explorer","epoch":1616624100},{"date":"12/07/2019","time":"02:49 AM","dir":true,"size":null,"filename":"en-US","parent":"C:\\Program Files\\Internet Explorer","epoch":1575715740},{"date":"12/07/2019","time":"02:09 AM","dir":false,"size":54784,"filename":"ExtExport.exe","parent":"C:\\Program Files\\Internet Explorer","epoch":1575713340},...]
```

# Oil

# Elvish