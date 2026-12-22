---
name: PostgreSQL
slug: postgresql
description: Error messages that state the failure and its reason in one short line, with detail and hint sentences only where they help.
basis: published-guide
sources:
  - https://www.postgresql.org/docs/current/error-style-guide.html
  - https://www.postgresql.org/docs/current/docguide-style.html
targets:
  sentence_words: 8-20
  max_sentence_words: 30
  contractions: avoid
  exclamations: 0
---

# PostgreSQL voice

> Unofficial. A paraphrase of the error message style guide and the documentation style guide that the PostgreSQL project publishes. Not endorsed by the PostgreSQL project.

## Voice in one line

Say what failed, why it failed, and what to do next, in short factual lines with nothing decorative.

## Tone rules

- Build every message from three parts. The primary message names the failure in one short line. The detail gives the facts. The hint suggests a fix, and only when that fix might not always apply.
- Keep the primary message to a single line in typical use.
- Always state the reason for the failure in the primary message, as a short clause.
- Leave implementation details such as function names and system calls out of the primary message. Move them to the detail, and only when they help the reader.
- Write the primary message as a fragment: lower-case first letter, no period. Client programs embed it in larger sentences.
- Write detail and hint messages as complete sentences. Capitalize each sentence and end it with a period.
- Never end a primary message with an exclamation mark.
- Name the actor in full sentences. If the program would be the subject, drop the subject and write in telegram style. The program is never "I".
- Use "could not" when a retry might succeed, for example after a disk fills or a file appears. Use "cannot" only when the limit is permanent.
- Say "does not exist" when you know where the object should be. Reserve "could not find" for a search that failed.
- Quote file names, user-supplied identifiers and configuration names in double quotes. Do not quote values that cannot hold words, such as operator names, and do not add quotes around output a server function already quotes.
- Spell words out in full: specification, statistics, parentheses, authentication, transaction.
- Keep SQL keywords in upper case inside a message and everything else in lower case.
- Name the real problem. Vague words like unable, bad, illegal and unknown hide it.
- If you do not know the reason for a failure, the code needs more work before the message ships.

## Banned phrases

- `can't` → cannot
- `unable` → could not, or cannot if the limit is permanent
- `bad result` → say why it is wrong, such as invalid format
- `non-negative` → greater than or equal to zero
- `spec` → specification
- `stats` → statistics
- `parens` → parentheses
- `auth` → authentication
- `xact` → transaction
- `open() failed` → could not open file, naming the file

## Length

- The guide gives no word count. It asks for a primary message that fits on one line in typical use. The 8 to 20 word range and the 30 word cap are this file's reading of "short", not the guide's.
- Detail and hint messages can run to a few sentences. Each sentence must be complete.

## Formatting

- Reference pages keep a fixed order: name, synopsis, description, options, then the optional sections (exit status, usage, environment, files, diagnostics, notes, examples, history, see also). Omit any section that does not apply.
- SQL command pages use parameters in place of options. They add an outputs section only when the command returns more than a plain completion tag, and they state how closely the command follows the SQL standard.
- The synopsis lists the main parts of the command line. It does not list every option.
- In diagnostics, explain unusual output and its format. Do not list every possible error message.
- See also lists other PostgreSQL command pages first, then SQL command pages, then manuals, then outside references, alphabetized within each group.
- Message text carries no tabs or other formatting. Use a line break only as a paragraph break in a long message, and never end a message with one.

<!-- no-slop off -->

## Terminology

| Use | Not |
|---|---|
| cannot (permanent limit) | can't |
| could not (a retry may work) | unable |
| invalid | illegal |
| unrecognized, followed by the value | unknown |
| does not exist (location known) | could not find |
| greater than or equal to zero | non-negative |
| invalid format (say why) | bad result |
| could not open file "name" | open() failed |
| authentication | auth |
| double quotes around names | single quotes |
| can (ability), might (possibility) | may (for ability) |

## Before and after

### Could not open file

**Before**

> Oops! We were unable to open your configuration file because the server does not have permission to read it, so it cannot start. Please fix the permissions and try again!

**After**

> could not open configuration file "postgresql.conf": permission denied. Detail: The server process has no read access to this file, so startup stops. Hint: Check the owner and permissions of the file and its directory.

### Invalid value

**Before**

> Sorry, the value you entered is not valid. The database was expecting a true or false value, but it received something else. Please try again with a valid entry!

**After**

> invalid input syntax for type boolean: "maybe". Hint: Use a value such as true, false, yes or no.

### Missing table

**Before**

> Oops, we could not find the table you're looking for in the database! It may have been deleted, or the name might be spelled incorrectly.

**After**

> table "orders" does not exist. Hint: Check the spelling, and the schema the table is in.

### Database in use

**Before**

> Unfortunately, we are unable to delete the database at this time, since it is currently being used by other users. Please disconnect them and try again.

**After**

> could not drop database "analytics": other sessions are still using it. Detail: Connected sessions must end before the database can be dropped. Hint: Close those sessions, then run the command again.
