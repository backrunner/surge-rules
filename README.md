# surge-rules

Personal Surge rule sets.

## Available Rule Sets

### Google Colab (`rules/colab.list`)

Routes Google Colab runtime assignment and runtime proxy traffic to a specified policy (e.g. `US`), placed **before** generic Google rules:

```ini
[Rule]
RULE-SET,https://raw.githubusercontent.com/backrunner/surge-rules/main/rules/colab.list,US
```

> Replace `US` with the exact name of your US policy/group in Surge.
