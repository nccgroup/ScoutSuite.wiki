# Introduction

Scout Suite provides a default set of rules that the authors have chosen to be the best compromise between breadth of coverage and a minimum number of false positives. While this default ruleset provides many insights into the configuration of AWS environments, using a custom ruleset will provide significantly improved value. We strongly recommend frequent users of the tool generate their own set of rules.

# Step 1: Clone an existing ruleset
Cloning an existing ruleset is recommended to provide you with the base structure needed for the addition or subtraction of rules.

![image](https://user-images.githubusercontent.com/17322874/53530504-05fa5580-3abe-11e9-8e53-69ff54e8d994.png)

# Step 2: Enable / Disable rules

You can enable or disable rules by giving the value of true or false, respectively, to the field `"enabled":`.

# Step 3: Modify the level associated with the rule

For each rule, the level (_i.e._ warning or danger) may be specified by entering either warning or danger next to the field `"level":`.

### Configure parameterized rules

Some rules require parameters, which provides the following advantages:

1. A rule definition may be referenced multiple times in the ruleset, with only its arguments' values changing.
2. Rules that require environment-specific values, such as IP addresses or security group IDs are defined identically for any Scout Suite user.

# Step 4: Run Scout Suite using the new ruleset

With the new ruleset created, you may use pass it to Scout Suite using the `--ruleset` command line argument, as illustrated below.

```
$ Scout aws --ruleset myruleset.json
```

If you already fetched the data and just wish to tweak the results, you may run a local analysis of the previously downloaded configuration using the `--local` argument.

```
$ Scout aws --local --ruleset myruleset.json
```