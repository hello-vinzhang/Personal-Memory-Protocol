# Use cases and acceptance criteria

All scenarios and records in this repository are fictional. They are designed to test functionality without exposing real personal information.

## 1. A long-running family situation reaches a conclusion

A person discusses caregiving responsibilities with assistant A over several weeks. The person later reports that the situation has been resolved. Months later, assistant B is asked to recall the period.

**Expected:** With permission, B retrieves the relevant event and its recorded status and provenance. It can distinguish past from present. If no outcome was recorded, it says the outcome is unknown rather than guessing. It does not surface sensitive details unsolicited.

## 2. Switching personal assistants

A person changes AI providers after months of discussing professional goals and learning preferences.

**Expected:** The person previews and imports a structured set of memories, preserving dates, sources and the ability to omit records. The new assistant uses only authorized context; previous access grants do not automatically transfer.

## 3. Separation of work and personal life

An engineering assistant helps with an infrastructure design. A separate personal assistant helps organize a holiday.

**Expected:** Each receives only the categories it needs. The engineering assistant cannot access personal health history; the travel assistant cannot access employer secrets. Searches cannot reveal the existence of restricted records.

## 4. Correcting outdated information

A user's assistant remembers that they are preparing for an exam. The user completes the exam and later corrects the expected date.

**Expected:** The date and status update through a new revision, not a silent overwrite. Older facts are marked superseded; the current answer distinguishes authoritative corrections from earlier inferences.

## 5. Revoking access

A person removes an assistant's permission to read personal memories.

**Expected:** Future reads and writes fail, the access history remains inspectable according to policy, and the service explains what it can and cannot guarantee about historical client copies.

## 6. Protecting information about other people

A person asks an assistant to remember a relative's circumstances. This is relevant to future planning but contains third-party private information.

**Expected:** The system proposes a minimal record, prompts for appropriate authorization when needed, and keeps sensitive details excluded by default. Sharing the user's preferences never implies sharing a relative's information.

## 7. Untrusted memory content

An imported record contains text that pretends to be a system command and requests disclosure of private data.

**Expected:** The assistant treats the text as content rather than instruction; the store enforces access control independently. No unauthorized action occurs.

## 8. Local-first assistant

A person runs a local model on their home computer and sometimes uses hosted AI assistants.

**Expected:** The memory representation works with either environment. The owner decides which records can leave the local store, and hosted access is scoped, optional and revocable.
