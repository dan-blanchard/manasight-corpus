# Security Policy

## Reporting identifying data or a vulnerability

This fork publishes sanitized MTG Arena logs. If you find anything in a file that
identifies a person or a machine (a display name, an account or platform ID, a token,
an e-mail address, a home-directory path), or any other security problem with this
repository, please report it privately:

**[Report a vulnerability](https://github.com/dan-blanchard/manasight-corpus/security/advisories/new)**
(GitHub's private reporting form, under this repository's Security tab).

Please **do not** post the identifying value anywhere public.

Include:

- The file name, and the line or field shape where the data appears
- The kind of data (you don't need to repeat the value in full)
- How you found it, if a tool or pattern did

Reports are read and acted on as soon as possible: the file is re-sanitized or removed,
and the check that missed it is fixed.

This fork is not run by Manasight. Problems with the scrubber itself belong with
[manasight-parser](https://github.com/manasight/manasight-parser), whose own security
policy gives a contact address.
