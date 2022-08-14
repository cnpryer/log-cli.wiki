Rough targets:

## v0.1.0

Basic session-less command line parsing. Implements the `view` subcommand.

```
log-cli view sample.log —keyword module2 —-date-range “2022-01-02::2022-01-02”

ln19: 2022-01-02 01:00:00,0 [info] module10  Message Subject: Text for a message.
ln20: 2022-01-02 02:00:00,0 [info] module1  Message Subject: Text for a message.
ln21: 2022-01-02 03:00:00,0 [debug] module12  Message Subject: Text for a message.
ln22: 2022-01-02 04:00:00,0 [warning] module11  Message Subject: Text for a message.
ln23: 2022-01-02 05:00:00,0 [info] module7  Message Subject: Text for a message.
ln24: 2022-01-02 06:00:00,0 [info] module6  Message Subject: Text for a message.
```

## v0.2.0

Turns the `view` subcommand into an interactive cli session. Implements more granular operations.

```
log-cli view sample.log

Viewing sample.log ✨ lines: 24 size: 10kb
> keyword module1 —latest

ln20: 2022-01-02 02:00:00,0 [info] module1  Message Subject: Text for a message.

> between dates 2022-01-02 2022-01-02

ln19: 2022-01-02 01:00:00,0 [info] module10  Message Subject: Text for a message.
ln20: 2022-01-02 02:00:00,0 [info] module1  Message Subject: Text for a message.
ln21: 2022-01-02 03:00:00,0 [debug] module12  Message Subject: Text for a message.
ln22: 2022-01-02 04:00:00,0 [warning] module11  Message Subject: Text for a message.
ln23: 2022-01-02 05:00:00,0 [info] module7  Message Subject: Text for a message.
ln24: 2022-01-02 06:00:00,0 [info] module6  Message Subject: Text for a message.

> tail

ln20: 2022-01-02 02:00:00,0 [info] module1  Message Subject: Text for a message.
ln21: 2022-01-02 03:00:00,0 [debug] module12  Message Subject: Text for a message.
ln22: 2022-01-02 04:00:00,0 [warning] module11  Message Subject: Text for a message.
ln23: 2022-01-02 05:00:00,0 [info] module7  Message Subject: Text for a message.
ln24: 2022-01-02 06:00:00,0 [info] module6  Message Subject: Text for a message.

> sort timestamp —descending

…

> sort slice -10: 

…
```