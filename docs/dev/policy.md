# Secure Application Development Policy

INEX has been ISO 27001:2022 Information Security Management System (ISMS) certified since 2023, and the further development of IXP Manager is within the scope of INEX's ISMS *Secure Application Development Policy*. This includes the review and merging of contributions from third parties.

This document outlines how specific requirements in the *Secure Application Development Policy* apply to the development of IXP Manager.

For information on supported versions, responsible disclosure and security contact information, please see [this policy](https://github.com/inex/IXP-Manager/security/policy).

## Security in the Application Development Process

Where possible, we will follow security best practices during the application development process, including:

* **Adoption of secure coding practises** provided by organisations such as [OWASP](https://owasp.org/www-project-top-ten/). In addition to internal knowledge and experience with secure coding practices, the use of recognised application frameworks, including Laravel, helps support this objective.
* Minimisation of attack surface area.
* Separation of duties.
* Employment of the principle of least privileges.
* Use the concept of default deny.
* Validation and sanitisation of input and output data.
* Provision of defence in depth.
* Employment of the 'Keep It Simple' principle.
* Avoidance of security by obscurity.

## Security of the Development Environment

As an open-source project, the protection of intellectual property via the secrecy of source code, etc., do not apply. However, the integrity of the source code is a critical concern. 

INEX uses GitHub for our secure version controlled repository. INEX has vendor-assessed GitHub and deems it suitable for this purpose. GitHub is SOC 3 and SO/IEC 27001:2022 certified and provides [CSA CAIQ](https://cloudsecurityalliance.org/star/registry/github-inc) details.

We employ GitHub's best current practices for the inex/IXP-Manager repository and the inex organisation, including:

* Two-factor authentication using only secure two-factor methods is required for all users.
* Principles of least privileges are applied to repository access.
* Branch protection rules are in place for the master/main and release-* branches. This means that contributors cannot commit code to these branches directly, but rather only via pull requests which a core developer must review.
* [Push protection](https://docs.github.com/en/enterprise-cloud@latest/code-security/secret-scanning/introduction/supported-secret-scanning-patterns#supported-secrets) is enabled for supported secrets.

For internal and third-party developers, we provide [a development database and a Vagrant development environment](https://docs.ixpmanager.org/latest/dev/vagrant/) that contains fake but production-like data. 

## Security in Application Change Control and Secure Coding Practices

IXP Manager development utilises formal change control procedures for any contributions to the code base via GitHub's Pull Request and Review tool chain. Only named core developers can approve pull requests and commit changes to the protected branches. These are currently only Barry O'Donovan and Nick Hilliard.

Anyone may subscribe to be notified of accepted pull requests and/or changes to the protected branches. All core developers receive these notifications. All pull requests, code changes and commit history can be seen on the inex/IXP-Manager GitHub repository by anyone.

On any commit or pull request, [IXP Manager's continuous integration system](https://docs.ixpmanager.org/latest/dev/ci/) runs, which includes:

* Unit testing of the application using the modified code. 
* Static code analysis which examines the source code to find potential bugs, security vulnerabilities, and code quality issues.

Before any release, and on an as-appropriate basis, we additionally run browser-based unit testing, which performs a thorough and complete test of all CRUD (Create, Read, Update, Delete) actions on the user interface.

At the time of writing, this includes 776 tests with 5,721 assertions. 
  
**A new version of IXP Manager requires all three of these continuous integration tests to pass before it can be released.**

Within the team, we employ secure coding practices with specific consideration given to the language, PHP, and the framework, Laravel. Integrated development environments such as PHPStorm or Visual Studio Code with PHP extensions are also used which also identify bugs and errors. 

Code reviews include checks for useful and appropriate documentation, as well as the removal of programming defects and legacy code, which can allow information security vulnerabilities to be exploited.


## Outsourced Development Control / Third-Party Contributions

All third-party contributions follow the same methodology outlined above. In addition, third-party contributions are only accepted by individuals or organisations who have [agreed to the contributor license agreement](https://docs.ixpmanager.org/latest/dev/cla/).

The use of AI development tools and IDE features is permitted. However, contributors must ensure such code is compatible with the CLA they have signed, and they must review the code and ensure it conforms to our standards before opening a pull-request. All AI-generated code will undergo standard testing and pull-request peer review.

Developers must review, and take responsibility for, all code committed to the project. AI agents therefore never commit, push or merge; the developer does. The repository includes guidance that instructs AI agents accordingly. See [AI-Assisted Development](ai.md).

Third parties contributing AI-assisted code must have a demonstrable history of software development, must have reviewed and be able to stand over the contribution themselves, and must disclose the AI tools used. Pull requests that we believe are predominantly AI-generated without experienced review may be closed with little or no comment, as they would shift the burden of review and long-term maintenance onto the development team; see [AI-Assisted Contributions](ai.md#ai-assisted-contributions).

## Supply-Chain Security

IXP Manager, like any modern web application, includes third-party libraries for both frontend and backend components. 

1. We utilise GitHub's [Dependabot](https://docs.github.com/en/code-security/getting-started/dependabot-quickstart-guide) service to notify us about vulnerabilities in the dependencies used in our IXP Manager repository. 
2. We subscribe to appropriate mailing lists and information sources regarding the core languages and frameworks we use.
3. We include composer and npm audits in our release procedure.

## Vulnerability Reporting and Responsible Disclosure

We maintain a [security policy](https://github.com/inex/IXP-Manager/security/policy) for vulnerability reporting, utilising GitHub's standard publishing location, where anyone seeking to report an issue would expect to find it. 

## Approved Tools

Internally, we use the following approved development tools:

1. [PHPStorm](https://www.jetbrains.com/phpstorm/) as the primary integrated development environment (IDE), including [Laravel Idea](https://plugins.jetbrains.com/plugin/13441-laravel-idea).
2. [Visual Studio Code](https://code.visualstudio.com/) as a secondary IDE.
3. AI-assisted development tools and IDE features within the JetBrains/PHPStorm ecosystem (Junie, Air, AI Assistant), Anthropic's Claude and any local models.  
4. Command line editors (joe, nano, vi).
5. [Laravel Herd](https://herd.laravel.com/), a native Laravel and PHP development environment for macOS. It includes PHP, Composer, NPM, Nginx, Redis, MySQL, SMTP catchers, etc.
6. [TablePlus](https://tableplus.com/), a modern and native GUI tool for relational databases.
7. [GitHub Desktop](https://desktop.github.com/download/), and command-line git.
8. [Vagrant](https://docs.ixpmanager.org/latest/dev/vagrant/) for creating virtualised development environments, with Parallels and VirtualBox.
9. The development requirements as published in the project's [composer.json](https://github.com/inex/IXP-Manager/blob/main/composer.json) and [package.json](https://github.com/inex/IXP-Manager/blob/main/package.json).
10. The approved tools for our CI/CD pipeline [are documented here](ci.md) and also [in our GitHub Actions workflows](https://github.com/inex/IXP-Manager/tree/main/.github/workflows).
11. The tooling for our documentation system [are detailed here](docs.md).
