# Identigon

Identigon makes a test copy of a PostgreSQL database with the personal data replaced by fictional
data. The copy has the same tables, row counts and links between rows, so software can be tested
against realistic data without using people's real details.

You decide what happens to each column, in a policy file that Identigon drafts from the database's
structure. If any column has no decision, Identigon stops rather than guessing.

- **Start here:** [Getting started](https://identigon.org/getting-started)
- **Download:** [the latest release](https://github.com/identigon/identigon/releases/latest), which
  needs Java 25
- **Source code:** [identigon/identigon](https://github.com/identigon/identigon), which holds the
  command-line tool and the two Java libraries it is built on

Identigon is open source under the MIT licence. Its bundled UK dictionary data is also covered by
the Open Government Licence.
