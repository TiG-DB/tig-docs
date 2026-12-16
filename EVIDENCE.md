## Evidence

Evidence is the unstructured files that support events: a photo of an MOT certificate, a scanned invoice, a boiler's warranty card.

They are for people and agents to check, and nothing directly reads data from them after they have been added to the repository (see `WHITEPAPER.md`). This document describes how they are named, added and kept.

It is a draft: [Open questions](#open-questions) lists what is still undecided.

### Layout

```
evidence/
  2024-03-11-invoice.jpg
  2024-03-11-mot-certificate.jpg
```

* Evidence files live in `/evidence`.
** Records may reference the files that support it in `evidence`. One file may support several records, such as a service history that lists every visit.
* A file's name is 1 to 100 characters: letters, digits, `.`, `_` and `-`, starting with a letter or digit. Names should say what the file is, usually starting with its date, so that a folder listing reads like the timeline: `2024-03-11-invoice.jpg`. Phone and scanner file names such as `IMG_0412.JPG` are valid but say little.
* Writers put files directly in `/evidence`. Readers must accept any path under it, including folders, so that a repository written by another tool can still be read.

### Writing

A writer rejects a new evidence file unless:

* its name follows the rules above,
* no file of that name is already in the repository, so a path always means the same file, and
* it is not empty.

Evidence may be added in the same commit as the record that lists it, or in an earlier one. Evidence that no record lists yet is allowed: a receipt may be photographed before any record is entered.

### Evidence never changes

Evidence files should never change their content. Mistakes can be made transcribing evidence and hence records may need to be modified or deleted. The evidence may then be deleted if all records that refer to them are removed.

Expunging them from the repository in this case is an open question, see Withdrawal below.

### Verifying

A verifier can check, besides what `EVENTS.md` requires, that no commit changes an evidence file that an earlier commit contains.

### Open questions

* **Size.** Phone photos are several megabytes each, and Git keeps every file for ever. A limit, a rule for downsizing, or somewhere to keep large files outside Git (`ROADMAP.md`, "Hosted storage needs a business plan"), if one is wanted.
* **File types.** Whether the standard names the types a reader can expect (JPEG, PNG, PDF), or leaves it to the writer.
* **Metadata.** Whether a writer should strip location and device details from photographs when it adds them, or leave the file as it was taken.
* **Withdrawal.** Evidence may turn out to contain something that must not be kept, such as another person's data. Immutability and the right to erasure pull in opposite directions, and encrypting subsets of history (`ROADMAP.md`, phase 3) may be the way through.
* **Links by hash.** Whether an event should record a hash of each file it lists, so that a copy of the repository can show that a file was not swapped when it was moved without its history.
* **Several files for one document.** The pages of a V5C or the photos of one invoice are separate files today.
