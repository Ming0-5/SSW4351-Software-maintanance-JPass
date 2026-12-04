# Task 3: Preliminary Program Comprehension (JPass)

Status: first pass. Based only on the `git ls-files` output. Source code and runtime behaviour not yet verified.

## Module structure (inferred from folder and file names)

| Package | Likely responsibility | Files to check |
|---|---|---|
| `jpass` | Application entry point | `JPass.java` |
| `jpass.ui` (with `action`, `helper`) | Windows, dialogs, menu actions, file and entry operations | `JPassFrame`, `EntryDialog`, `FileHelper`, `EntryHelper` |
| `jpass.data` | Holds and manages password entries | `DataModel`, `EntriesRepository` |
| `jpass.xml` | Entry structure and XML conversion | `Entries`, `Entry`, `XmlConverter` |
| `jpass.io` | Reading and writing JPass streams | `JPassInputStream`, `JPassOutputStream` |
| `jpass.crypt` (with `io`) | Encryption and decryption | `Aes256`, `Cbc`, `CryptInputStream`, `CryptOutputStream` |
| `jpass.util` | Shared helpers and configuration | `Configuration`, `CryptUtils`, `ClipboardUtils` |

## Likely main features (to verify)

- Create, open and save a password file
- Add, edit, duplicate, delete and search entries
- Generate passwords
- Import and export
- Several interface languages

## Execution flow to trace (hypothesis)

Opening a password file:
`JPassFrame` -> `FileHelper` -> `EntriesRepository` -> `JPassInputStream` -> `CryptInputStream` -> `XmlConverter` -> `DataModel` -> table refresh

## Verification checklist

| Claim | Where to check | Result |
|---|---|---|
| `JPass.java` starts the main window | `main` method | Not checked |
| `FileHelper` handles opening files | `FileHelper.java` | Not checked |
| Call order in the flow above is correct | Breakpoints while opening a test file | Not checked |
| Encryption uses AES-256 in CBC mode | `Aes256.java`, `Cbc.java` | Not checked |
| Entries are stored as XML before encryption | `XmlConverter.java`, `EntriesRepository.java` | Not checked |

## AI usage record

| Tool | Purpose | Verification done |
|---|---|---|
| Claude | Preliminary overview from the file list | None yet |