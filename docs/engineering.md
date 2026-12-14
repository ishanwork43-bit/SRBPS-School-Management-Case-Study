[← Case study](../README.md)

# Engineering decisions

## How should a shared office handle simultaneous edits?

Two administrators can open the same admission. Imagine one corrects the class while the other still has an older copy open. Saving that older copy unconditionally could undo the correction.

Each edit carries the version the administrator opened. The application checks that version when saving and asks the administrator to reload if another change has landed. Revision history gives the office a record of past changes.

**Trade-off.** The second editor may need to reapply a change. For a two-person office, that is easier to explain than an automatic merge of conflicting student details.

## How can one record work on a phone and on paper?

A mobile form benefits from stacked fields, clear labels and generous tap targets. Printed forms need predictable page breaks and room for long entries. I used the saved admission as the source for a separate A4 print layout so staff can reopen and reprint it without entering details again.

Local browser checks produced 32 A4 outputs. These checks establish page dimensions. Physical printers can still apply their own margins and scaling.

## What makes a spreadsheet download trustworthy?

A successful download says little about the contents of a report. Hindi text, punctuation, empty fields and values that spreadsheet programs might interpret as formulas all need deliberate handling.

The portal retrieves authorized rows in batches and prepares the file in a browser Web Worker. The local checks read both CSV and XLSX files back, compared row counts and checked text handling, including formula-like input. During the staging trial, an administrator also completed the fresh verification and downloaded both formats.

**Lesson.** Check the user journey and the contents of the resulting file separately.

## How do you demonstrate recoverability without using school data?

I used generated admissions with multiple revisions to exercise encrypted backup and isolated restoration. The checks compared the reconstructed dataset with the expected records and confirmed that sessions were excluded.

| Local exercise | Synthetic admissions | Revisions | Export readback | Restore |
| --- | ---: | ---: | --- | --- |
| Initial design target | 500 | 1,500 | CSV and XLSX passed | Passed |
| Growth scenario | 5,000 | 15,000 | CSV and XLSX passed | Passed |

These were earlier local engineering exercises. The deployed release runs daily encrypted backups for records with uploads disabled. The local results cannot establish live recovery time, peak traffic capacity or actual enrolment.

## Why separate the website from the office workflow?

Families need fast access to school information and a way to ask questions. The office needs a persistent register with restricted access. Keeping these responsibilities separate lets the website remain useful to visitors without exposing a student directory or asking parents to enter sensitive details on a public page.

[View the architecture](../README.md#system-architecture) · [Résumé summary](resume.md)
