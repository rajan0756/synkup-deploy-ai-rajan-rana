# Syllabus Retrieve

**Track:** Retrieve

Syllabus Retrieve is a document question-answering tool for course
questions. A student or junior team member enters a question in plain
language, and the tool answers it using only the supplied course documents.
Every answer includes a citation to the exact passage that supports it.

## Who it is for

- Junior students and team members who need a quick answer to a syllabus
  question.
- Course owners who want answers to remain tied to official documents.
- Anyone who needs to know *where* an answer came from, not only *what* the
  answer says.

## What it does

1. Accepts a question.
2. Searches the uploaded syllabus and course documents.
3. Builds an answer only from relevant passages.
4. Cites the supporting passage with the document name and location.

For example:

> **Question:** When is the first project due?

> **Answer:** The first project is due on Friday, 18 October.
>
> **Citation:** `course-syllabus.pdf`, "Assessment dates", p. 3

If the documents do not contain an answer, the tool should say that it cannot
find one instead of inventing an answer.

## Repository status

This repository is an initial scaffold: the README is present, but there is
currently no application source code or dependency manifest. The run
instructions below describe the deployment contract for the implementation;
they are not a claim that a server is already available.

## How to run

### Prerequisites

Install and configure the following for the deployment environment:

- A course document collection containing syllabus or policy PDFs
- A language model API key
- A document-indexing service or local vector database
- An environment that can serve a web application

Keep API keys in environment variables or a secrets manager; never commit
them to this repository.

### Configure and start

Once the application implementation is added, provide the following
environment variables and package start command in the deployment
configuration:

```text
DOCUMENT_SOURCE=<path-or-URL-to-course-documents>
MODEL_API_KEY=<your-secret-key>
APP_PORT=<port-number>
```

Then start the application using the command documented in the project package
configuration, for example:

```bash
npm install
npm start
```

Use the corresponding Python, container, or other package command if that
implementation replaces the example above. A stranger should be able to find
the exact command in the deployment manifest before starting the service.

### Try it

Open the application's question page, enter a syllabus question, and verify
that the response:

- answers only from the uploaded documents;
- identifies the source document;
- cites a passage that supports the answer; and
- returns "not found" when the documents do not contain the answer.