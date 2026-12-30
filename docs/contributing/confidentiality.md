# Confidentiality

A repository, an issue and a pull request hold nothing of a customer and nothing from a confidential source. This page
says what to use instead, and what to keep out.

## Rules

- <a id="cnf-1"></a>CNF-1 DO use synthetic examples and fixtures, such as the support desk with the prefix `sd_`, never
  a customer's solution or a Microsoft sample company. The kernel, the build SDK, the command line and the frontend are
  public
- <a id="cnf-2"></a>CNF-2 DO NOT put customer names, project codes, customers' solutions, or text from a decompiled or
  confidential Microsoft source into a repository, an issue or a pull request. The history keeps it after a later commit
  removes it

## Related

- [Support desk](../design/purpose.md#example): the synthetic example of every document
- [Working across repositories](working-across-repositories.md): how a public repository names the private backend
- [Recording Dataverse behavior](recording-dataverse-behavior.md#evidence): the evidence a document may cite
