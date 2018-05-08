Global configs are processed from the file without runnig any conditionals or scripts.

## UDPComment

```
UDPComment="
```

This sets the character sequence to use when commenting out lines. The sequence has no specific length, so it can be used also on systems that use a multi character comment. This is also used when the output-type is set to mini to detect commented lines to remove.

Defaults to `#`