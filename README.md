# Static Code Analysis Tool for JavaScript

A Windows desktop tool, written in C#, that reads JavaScript code and points out possible security vulnerabilities. It was developed as my bachelor thesis in Informatics Engineering (Instituto Politécnico de Bragança, 2023-2024).

**[Read the thesis in English (PDF)](docs/thesis-en.pdf)** (translated from the Portuguese original)

## What it does

The tool can analyse a single file, a folder or a public GitHub repository. It then creates an HTML report with the code of each file, where the possible vulnerabilities are highlighted and listed with their type, line number and risk level.

It looks for nine types of vulnerability:

- Cross-Site Scripting (XSS)
- Client DOM open redirect
- Log forging
- Hardcoded passwords
- Hardcoded cryptography keys
- Unprotected cookies
- Iframe without sandbox
- Target blank
- Deprecated jQuery symbols

## How it works

For XSS, the code is parsed into an Abstract Syntax Tree (AST) with [Esprima](https://github.com/sebastienros/esprima-dotnet). The tool goes through the tree with the visitor pattern, looks for dangerous assignments and calls, and checks whether a variable was passed to a known sanitising function. The other eight types are found with a syntactic search, using regular expressions.

<p align="center">
  <img src="docs/images/main-window.png" alt="Main window with the options to analyse a GitHub repository, a file or a folder" width="260">
</p>

## Run it

You need Windows and the .NET 8 SDK. Open `JavaScriptDetector.sln` in Visual Studio 2022 and press **Start**, or run `dotnet run` in the project folder.

## Results

The tool was tested on 69 small examples written for the thesis:

| Metric | Result |
|---|---|
| Accuracy | 79.71% |
| Precision | 78.57% |
| False positive rate | 29.03% |

The number of examples is small, and the detection of hardcoded passwords and keys depends on common variable names. Chapter 5 of the thesis has the results for each vulnerability.

## Follow-up research

The tool only recognises sanitisers from a fixed list of names. In a follow-up project I tested whether machine learning models can do better by learning from real code: [machine-learning-javascript-detector](https://github.com/covan182/machine-learning-javascript-detector).
