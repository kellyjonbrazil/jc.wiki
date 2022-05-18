# Bash
You will typically use JSON filter utilities like `jq`, `jello`, `jp`, etc. to work with JSON output in Bash.
```
$ myvar=$(dig www.google.com | jc --dig | jq -r '.[0].answer[0].data')
$ echo $myvar
64.233.185.104

$ myvar=$(jc dig www.google.com | jello -r '_.[0].answer[0].data')
$ echo $myvar
64.233.185.104
```
- `jq` documentation: https://devdocs.io/jq/
- `jello` documentation: https://github.com/kellyjonbrazil/jello
- `jp` documentation: https://jmespath.org/tutorial.html

# NGS

# PowerShell
You can use the `ConvertFrom-Json` utility to parse JSON output from jc
```
PS C:> myvar = dig www.google.com | jc --dig | ConvertFrom-Json
PS C:> Write-Output $myvar[0].answer[0].data
64.233.185.104
```
> See https://techgenix.com/json-with-powershell/ for more info.

# cmd.exe (Windows)
You can use `jq`, `jello`, `jp`, and other JSON filter utilities on the legacy command line and in batch files
```
C:> dig www.google.com | jc --dig | jq -r ".[0].answer[0].data"
64.233.185.104

C:> jc dig www.google.com | jello -r "_.[0].answer[0].data"
64.233.185.104
```
- `jq` documentation: https://devdocs.io/jq/
- `jello` documentation: https://github.com/kellyjonbrazil/jello
- `jp` documentation: https://jmespath.org/tutorial.html

# Oil
You can use the `json read` builtin to read JSON data into a variable
```
$ dig www.google.com | jc --dig | json read myvar
$ write $myvar[0]['answer'][0]['data']
64.233.185.104
```

> See https://www.oilshell.org/preview/doc/json.html for more info.

# Elvish
You can use the `from-json` builtin to read JSON data into a variable
```
$ myvar = dig www.google.com | jc --dig | from-json
$ put $myvar[0]['answer'][0]['data']
▶ 64.233.185.104
```

> See https://elv.sh/ref/builtin.html for more info.

# Nu Shell
You can use the `from json` builtin to read JSON data into a variable
```
> myvar = dig www.google.com | jc --dig | from json
> echo $myvar | get 0.answer.0.data
64.233.185.104
```

> See https://www.nushell.sh/book/ for more info.