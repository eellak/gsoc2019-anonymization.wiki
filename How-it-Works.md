The anonymizer service uses regular expressions to identify sensitive information in the text.

Each regural expression is considered a pattern. All patterns are stored in [patterns.json](https://github.com/eellak/gsoc2019-anonymization/blob/master/anonymizer/patterns.json) file.

You can turn off a pattern by simply setting `"active": "False"`.

