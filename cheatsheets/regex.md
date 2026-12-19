# Regex Cheatsheet

For grep, sed, rg (ripgrep) and ag (the silver searcher).
Source: GNU grep manual, Regular Expressions chapter
https://www.gnu.org/software/grep/manual/html_node/Regular-Expressions.html

## Flavors

| Tool | Default        | Other flavors        |
| ---- | -------------- | -------------------- |
| grep | BRE            | `-E` ERE, `-P` PCRE  |
| sed  | BRE            | `-E` ERE             |
| rg   | Rust, like ERE | `-P` PCRE            |
| ag   | PCRE           |                      |

**BRE**: `? + { } | ( )` are plain characters; write `\? \+ \{ \} \| \( \)`
to use them as operators. ERE, rg and ag work the opposite way.

Flags: `-i` ignore case, `-w` whole words, `-o` print only the match,
`-v` invert, `-F` literal string, no regex (ag: `-Q`).

## POSIX character classes

The brackets are part of the name, so a class goes inside a bracket expression:
`[[:digit:]]`, `[^[:space:]]`, `[[:alnum:]_-]`.
A bare `[:digit:]` means "one of `: d i g t`": grep refuses it,
rg matches it without warning.

| Class        | Matches                                     |
| ------------ | ------------------------------------------- |
| `[:alpha:]`  | letters, `A-Za-z`                           |
| `[:digit:]`  | digits, `0-9`                               |
| `[:alnum:]`  | letters and digits, `0-9A-Za-z`             |
| `[:upper:]`  | uppercase letters, `A-Z`                    |
| `[:lower:]`  | lowercase letters, `a-z`                    |
| `[:xdigit:]` | hex digits, `0-9A-Fa-f`                     |
| `[:space:]`  | whitespace: space, tab, `\n \v \f \r`       |
| `[:blank:]`  | space and tab only                          |
| `[:punct:]`  | punctuation and symbols: visible, not alnum |
| `[:graph:]`  | visible chars: alnum + punct                |
| `[:print:]`  | printable chars: alnum + punct + space      |
| `[:cntrl:]`  | control chars, octal 000-037 and 177        |

## Bracket expressions

| Expr       | Matches                                              |
| ---------- | ---------------------------------------------------- |
| `[abc]`    | one char: a, b or c                                  |
| `[^abc]`   | one char that is not a, b or c                       |
| `[a-z0-9]` | ranges (`LC_ALL=C` gives plain byte order)           |
| `[]a]`     | literal `]`: put it first, also `[^]a]`              |
| `[a-]`     | literal `-`: put it last                             |
| `[a^]`     | literal `^`: anywhere but first                      |
| `[.*+?$]`  | other special chars are literal inside brackets      |

Backslash inside brackets: literal in grep and sed,
an escape in rg and ag (`[\\]` for `\`).

## Shorthands

```
          matches                          grep  sed  rg  ag
\w  \W    word char [_[:alnum:]] / not     ✓     ✓    ✓   ✓
\s  \S    whitespace [[:space:]] / not     ✓     ✓    ✓   ✓
\d  \D    digit [0-9] / not                -P    ✗    ✓   ✓
\t        tab                              -P    ✓    ✓   ✓
\b  \B    word edge / not a word edge      ✓     ✓    ✓   ✓
\<  \>    start / end of word              ✓     ✓    ✓   ✗ (use \b)
```

Where a shorthand is missing, use the class: `[[:digit:]]`, or `$'\t'` in bash.

## Operators

```
ERE, rg, ag       BRE (grep, sed)        meaning
.                 .                      any char
^   $             ^   $                  start / end of line
*                 *                      0 or more
+                 \+                     1 or more
?                 \?                     0 or 1
{3} {3,} {3,5}    \{3\} \{3,\} \{3,5\}   3 / 3 or more / 3 to 5 times
a|b               a\|b                   a or b
(ab)              \(ab\)                 group, captured
\1 .. \9          \1 .. \9               text matched by group n (rg: needs -P)
```

## PCRE extras (rg, ag, grep -P)

```
*?  +?  ??        lazy: shortest match (in grep -E, *? is not lazy)
(?:ab)            group, not captured
(?i)              ignore case from here on
(?=x)  (?!x)      followed by x / not followed by x      rg: needs -P
(?<=x) (?<!x)     preceded by x / not preceded by x      rg: needs -P
\K                drop what matched so far from -o       rg: needs -P
```

## Replacement (sed s///, rg -r; ag can't replace)

```
sed               rg -r              meaning
&                 $0                 whole match
\1                $1   ${1}x         group 1 (braces when text follows)
\U \L ... \E      -                  uppercase / lowercase (GNU sed)
```

## Examples

```
grep -Ev '^[[:space:]]*(#|$)' f       # drop comments and blank lines
grep -oE '\b[[:xdigit:]]{40}\b' f     # git sha1s
grep -oP 'version=\K[0-9.]+' f        # only the value after version=
grep -w 'id\|uid' f                   # BRE alternation
rg -o '\b\d{1,3}(\.\d{1,3}){3}\b'     # IPv4-like addresses
rg -o 'user=(\w+)' -r '$1'            # print group 1 only (files untouched)
ag 'foo(?=\()'                        # foo followed by (
sed -E 's/[[:space:]]+$//' f          # trim trailing whitespace
sed -E 's/^([^=]+)=(.*)/\2=\1/' f     # swap key=value
LC_ALL=C grep '[a-z]' f               # byte-order ranges, faster
```

