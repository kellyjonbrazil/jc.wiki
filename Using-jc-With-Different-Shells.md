# Bash
You will typically use JSON filter utilities like `jq`, `jello`, `jp`, etc. to work with JSON output in Bash.
```
$ date | jc --date | jq -r .iso
2022-05-17T15:37:51

$ jc date | jello _.epoch
1652827071
```
- `jq` documentation: https://devdocs.io/jq/
- `jello` documentation: https://github.com/kellyjonbrazil/jello
- `jp` documentation: https://jmespath.org/tutorial.html

# NGS

# PowerShell
You can use the `ConvertFrom-Json` utility to parse JSON output from jc
```
PS C:> systeminfo | jc --systeminfo | ConvertFrom-Json | $_.os_name
Microsoft Windows 10 Enterprise
```
> See https://techgenix.com/json-with-powershell/ for more info.

# cmd.exe (Windows)
You can use `jq`, `jello`, `jp`, and other JSON filter utilities on the legacy command line and in batch files
```
C:> dir | jc --dir | jq .[3].size
54784
```
- `jq` documentation: https://devdocs.io/jq/
- `jello` documentation: https://github.com/kellyjonbrazil/jello
- `jp` documentation: https://jmespath.org/tutorial.html

# Oil
You can use the `json read` builtin to read JSON data into a variable
```
$ date | jc --date | json read myvar
$ write $myvar['iso']
2022-05-17T15:37:51
```

> See https://www.oilshell.org/preview/doc/json.html for more info.

# Elvish
You can use the `from-json` builtin to read JSON data into a variable
```
$ myvar = date | jc --date | from-json
$ put $myvar['iso']
▶ 2022-05-17T15:37:51
```

> See https://elv.sh/ref/builtin.html for more info.