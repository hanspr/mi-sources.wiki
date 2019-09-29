
# Syntax files

The syntax files is written in yaml-format and specify how to highlight
languages.

mi-ide's builtin syntax highlighting tries very hard to be sane, sensible and
provide ample coverage of the meaningful elements of a language. mi-ide has
syntax files built in for over 100 languages now! However, there may be
situations where you find mi-ide's highlighting to be insufficient or not to your
liking. The good news is that you can create your own syntax files, and place them
in  `~/.config/mi-ide/syntax` and mi-ide will use those instead.

### Filetype definition

You must start the syntax file by declaring the filetype:

```yaml
filetype: go
```

#### Detect definition

Then you must provide information about how to detect the filetype:

```yaml
detect:
    filename: "\\.go$"
```

mi-ide will match this regex against a given filename to detect the filetype. You
may also provide an optional `header` regex that will check the first line of
the file. For example:

```yaml
detect:
    filename: "\\.ya?ml$"
    header: "%YAML"
```

#### Syntax rules

Next you must provide the syntax highlighting rules. There are two types of
rules: patterns and regions. A pattern is matched on a single line and usually a
single word as well. A region highlights between two patterns over multiple
lines and may have rules of its own inside the region.

Here are some example patterns in Go:

```yaml
rules:
    - special: "\\b(break|case|continue|default|go|goto|range|return)\\b"
    - statement: "\\b(else|for|if|switch)\\b"
    - preproc: "\\b(package|import|const|var|type|struct|func|go|defer|iota)\\b"
```

The order of patterns does matter as patterns lower in the file will overwrite
the ones defined above them.

And here are some example regions for Go:

```yaml
- constant.string:
    start: "\""
    end: "\""
    rules:
        - constant.specialChar: "%."
        - constant.specialChar: "\\\\[abfnrtv'\\\"\\\\]"
        - constant.specialChar: "\\\\([0-7]{3}|x[A-Fa-f0-9]{2}|u[A-Fa-f0-9]{4}|U[A-Fa-f0-9]{8})"

- comment:
    start: "//"
    end: "$"
    rules:
        - todo: "(TODO|XXX|FIXME):?"

- comment:
    start: "/\\*"
    end: "\\*/"
    rules:
        - todo: "(TODO|XXX|FIXME):?"
```

Notice how the regions may contain rules inside of them. Any inner rules that
are matched are then skipped when searching for the end of the region. For
example, when highlighting `"foo \" bar"`, since `\"` is matched by an inner
rule in the region, it is skipped. Likewise for `"foo \\" bar`, since `\\` is
matched by an inner rule, it is skipped, and then the `"` is found and the
string ends at the correct place.

You may also explicitly mark skip regexes if you don't want them to be
highlighted. For example:

```yaml
- constant.string:
    start: "\""
    end: "\""
    skip: "\\."
    rules: []
```

#### Includes

You may also include rules from other syntax files as embedded languages. For
example, the following is possible for html:

```yaml
- default:
    start: "<script.*?>"
    end: "</script.*?>"
    rules:
        - include: "javascript"

- default:
    start: "<style.*?>"
    end: "</style.*?>"
    rules:
        - include: "css"
```

My best recommendation is to study the perl highlighting rules, I have worked on this one  extensively and it has many interesting tricks, is perhaps one most complex ones and has many useful examples.

```yaml
filetype: perl

detect:
    filename: "(\\.pl|\\.pm|\\.cgi)$"
    header: "#!.+?perl"

rules:

#(A) Make sub name (blue)
    - type: "sub \\w+"
    - constant.number: "[0-9]+(\\.[0-9]+)?([Ee][\\-\\+]?[0-9]+)?"
    - symbol.operator: "\\+\\+|\\-\\-|\\*\\*|\\!|\\~|\\|\\+|\\-|[!=]\\~|\\*|/|%|<<|>>|<|>|[<>=!]=|<=>|&|\\|\\^|&&|\\.\\.|\\.\\.\\.|\\?|:|=|\\*\\*=|\\+=|\\*=|&=|\\|\\||\\.=|%=|\\^=|\\bx\\b"
#(B) Personal methods
    - method.other: "\\$?[A-Za-z0-9_]+->(fnumeric|fnumeric_hash|UC|str_safe|str_quote|hash_quote|hash_decode|hash_encode|str_decode|str_encode|FileUpload|equal|download|file_data|container_connect|setError|OK|redirect|container_delete|file_delete|upload|EOF|BOF|move(next|previous|last|first)|itemvalue|recordcount|recordtotal|error_number|hash_quote|update|insert|getHash(_ref)?|fnumeric|Alert|Error|equal|connectdb|round|\\w+)"
# Common perl methods methods (highlight my must common personal methods so they stand out)
    - method: "\\$?[A-Za-z0-9_]+->(execute|(get|fetch)(row_hashref|Attribute)|connect|set|get)?"
#(A) Mase sub red, but name remains blue from first rule
    - statement: "\\b(break|continue|do|each|else|elsif|foreach|for|if|last|local|my|next|our|package|return|sub|unless|until|while|__FILE__|__LINE__|__PACKAGE__|require)\\b"
    - statement: "\\b(sprintf|printf|print|accept|alarm|atan2|bind|binmode|bless|caller|chdir|chmod|chomp|chop|chown|chroot|closedir|close|connect|crypt|dbmclose|dbmopen|defined|delete|dump|endgrent|endhostent|endnetent|endprotoent|endpwent|endservent|eval|exec|exists|exit|fcntl|fileno|flock|fork|format|formline|getc|getgrent|getgrgid|getgrnam|gethostbyaddr|gethostbyname|gethostent|getlogin|getnetbyaddr|getnetbyname|getnetent|getpeername|getpgrp|getppid|getpriority|getprotobyname|getprotobynumber|getprotoent|getpwent|getpwnam|getpwuid|getservbyname|getservbyport|getservent|getsockname|getsockopt|glob|gmtime|goto|grep|hex|import|index|ioctl|join|keys|kill|lcfirst|lc|length|link|listen|localtime|log|lstat|map|mkdir|msgctl|msggetmsgrcv|msgsnd|new|oct|opendir|open|ord|pack|pipe|pop|pos|prototype|push|quotemeta|rand|readdir|readlink|read|recv|redo|rename|reset|reverse|rewinddir|rindex|rmdir|scalar|seekdir|seek|select|semctl|semget|semop|send|setgrent|sethostent|setnetent|setpgrp|setpriority|setprotoent|setpwent|setservent|setsockopt|shift|hmctl|shmget|shmread|shmwrite|shutdown|sin|sleep|socketpair|socket|sort|splice|split|sqrt|srand|stat|study|substr|symlink|syscall|sysread|sysseek|system|syswrite|telldir|tell|tied|tie|times|time|truncate|ucfirst|umask|undef|unlink|unpack|unshift|untie|utime|values|waitpid|wantarray|warn|write|wait|abs|chr|cos|die|exp|uc|ref|int|each|eof|vec)\\b"
#(C) Personal keywords
    - type.keyword1: "ReadParse|PrintHeader|SetSystemTime|user_check|Vars"
    - symbol.brackets: "(\\{|\\})"
    - symbol.brackets: "(\\(|\\))"
    - symbol.brackets: "(\\[|\\])"
    - symbol.operator: "\\b(x|lt|gt|le|ge|eq|ne|cmp|not|and|or|xor)\\b"
    - preproc: "use .+?$"
#(D) Make escaped quotes in between quotes not to finish the highlight earlier
    - constant.string: "\"[^\"\\\\]*(?:\\\\.[^\"\\\\]*)*\""
#(E) Block rules have a bug that does not colors correctly the information at the left, separate single line qq strings from multiline using different quote string “
    - constant.string: "qq“.*“"
    - symbol.tag: "</?[A-Za-z0-9:]+/?[ >]"
    - identifier.var: "([\\$@%]|\\$\\#)\\$*[a-zA-Z_][a-zA-Z0-9_]*"
    - constant.tag: "&[\\w]{2,5};"
    - todo: "\\$?([A-Za-z0-9_])+(::[A-Za-z0-9_]+)+(->)?"
#(F) Be careful to use none gluttony "?" correctly
    - constant.string: "\'.*?\'"
    - comment: ";[ \\t]+#.*"
    - comment:
        start: "^[ \\t]*#.*"
        end: "$"
        rules: []
    - constant.string:
        start: "q’"
        end: "’[\\)\\'\\\"]*?;"
        rules: []
#(G) Non includes work better when you tray to mix 2 or more because the rules of the second include overrules all from the first include
#    If you pull out all the rules, you can re arrange them so they do not have conflicts (HTML & Javascript & CSS together in this rule set)
    - default:
        start: "qq[\\|¡°”]"
        end: "[\\|¡°”][\\)\\'\\\"]*?;"
        rules:
            - constant.number: "\\b[-+]?([1-9][0-9]*|0[0-7]*|0x[0-9a-fA-F]+)([uU][lL]?|[lL][uU]?)?\\b"
            - constant.number: "\\b[-+]?([0-9]+\\.[0-9]*|[0-9]*\\.[0-9]+)([EePp][+-]?[0-9]+)?[fFlL]?"
            - constant.number: "\\b[-+]?([0-9]+[EePp][+-]?[0-9]+)[fFlL]?"
            - identifier: "[A-Za-z_][A-Za-z0-9_]*[[:space:]]*[(]"
            - symbol.brackets: "(\\{|\\})"
            - symbol.brackets: "(\\(|\\))"
            - symbol.brackets: "(\\[|\\])"
            - symbol.brackets: "(\\{|\\})"
            - symbol.brackets: "(\\(|\\))"
            - symbol.brackets: "(\\[|\\])"
            - symbol.operator: "[-+/*=<>!~%?:&|]"
            - statement: "\\b(async|await|break|case|catch|const|continue|debugger|default|delete|do|else|export|finally)\\b"
            - statement: "\\b(super|switch|this|throw|try|typeof|var|void|while|with|yield|alert)\\b"
            - error: "\\b(enum|implements|interface|package|private|protected|public)"
            - constant: "\\b(null|undefined|NaN)\\b"
            - constant: "\\b(true|false)\\b"
            - type: "\\b(Array|Boolean|Date|Enumerator|Error|Function|Math)\\b"
            - type: "\\b(Number|Object|RegExp|String|insert|into|values|update|set|delete|select|from|where|and|or|isnull|join|left|right|outer|as|order by|limit|distinct|on)\\b"
            - constant: "\\\\[0-7][0-7]?[0-7]?|\\\\x[0-9a-fA-F]+|\\\\[bfnrt'\"\\?\\\\]"
            - comment: "^#!.*/(env +)?node( |$)"
            - identifier.var: "([\\$@%]|\\$\\#)\\$*[a-zA-Z_][a-zA-Z0-9_]*"
            - comment: "[ \\t;]// .*$"
            - symbol.tag: "</?.+?/?>"
            - symbol.tag: "</?[A-Za-z0-9:]+/?[ >]"
            - special: "&[^;[[:space:]]]*;"
            - constant.tag: "&[\\w]{2,5};"
            - identifier.var: "([\\$@%]|\\$\\#)\\$*[a-zA-Z_][a-zA-Z0-9_]*"
            - symbol: "[:=]"
            - type.keyword1: "\\w+=['\"]"
            - constant.string: "'.*?'"
            - constant.string: "\".*?\""
            - type.keyword: "(alt|bgcolor|(margin)?height|href|id|label|longdesc|name|on(click|focus|load|mouse(over|out)|key(press|up|down)|blur|change|submit|(un)?load)|size|(col|row)?span|src|target|type|value|(margin)?width|cell(spacing|padding)|border|class|method|(enc)?type|maxlength|style|language|action1rel)="
            - constant.number: "(?i)#[0-9A-F]{6,6}"
            - constant.string.url: "(ftp(s)?|http(s)?|git|chrome)://[^ 	]+"
            - comment: "<!--.+?-->"
            - preproc: "<!DOCTYPE.+?>"
#(F) Make function name (blue)
            - type: "function \\w+"
            - statement: "\\b(for|function|extends|get|if|import|from|of|instanceof|let|new|return|set)\\b"
#(F) Make func (red), but name remains blue
            - identifier.var: "([\\$@%]|\\$\\#)\\$*[a-zA-Z_][a-zA-Z0-9_]*"
            - comment: "^//.*$"

```
