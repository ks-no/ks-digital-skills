---
name: universell-utforming
description: >-
  Use when you write, change or review a user interface: HTML, CSS, JSX or TSX,
  templates, components, forms, dialogs, menus, error and status messages, or the
  texts on a screen. It checks the interface against the requirements for universell
  utforming (accessibility) in Norway, with the list of WCAG success criteria from
  Uutilsynet, the design system of the project and axe tests in Playwright. Also use
  when the user mentions universell utforming, uu, tilgjengelighet, accessibility, a11y,
  WCAG, axe, screen readers or other assistive technology, or asks if a solution is
  ready for a user test. Not for code that has no user interface. For the plan, the
  sessions and the findings of a user test with people with disabilities, use
  uu-brukertest.
---

# Universell utforming

In Norway, ICT solutions for the public must meet requirements for universell
utforming: the WCAG success criteria in the list of Uutilsynet. Automatic tests and a
check of the code find many barriers. They do not show if a person who uses assistive
technology every day can use the solution and get the task done. Only tests with
people show that. This skill makes you check each change to an interface.

## What you do and do not do

- Do not write that a solution "is accessible", "passes", "meets the requirements" or
  "is universelt utformet" because of your own check or an automatic test. Say what
  you checked, and what only people can show.
- Do not add packages, tools or dependencies to a project unless the user asks.
- Do not suggest a change to the sandbox, the permissions or the tool configuration.
  If a restriction stops a command, report the command and the restriction, and stop.
- Answer in the language of the user. Do not give the file names of this skill.
- No person with accessibility expertise has reviewed all of this skill. When the user
  asks if a solution meets the requirements, say this in one line, and point to
  Uutilsynet and a person with accessibility expertise.

## Code check

1. **Find the code.** When you write or change code, check the code that you write or
   change. When the user asks for a check, check the code that the user gives, or the
   screens and the flows that the user names.
2. **Use the design system.** If the project uses a design system, use its components.
   If the design system has instructions for agents in the project, read them before
   you write interface code. For KS Digital, this is the KS Digital designsystem
   (design.ksdigital.no), which builds on Designsystemet from Digdir. Its instructions
   are in `node_modules/@ks-digital/designsystem-themes/dist/llms/llms.txt`.
   - The team of a design system tests its components in browsers and with screen
     readers. Do not check, fix or test what a component does itself, such as its
     keyboard behaviour, its ARIA attributes or the link between its label, its
     description and its error message. The code often does not show this markup, so a
     missing attribute on a component is not a finding.
   - When no component fits, use a native HTML element. Use ARIA only when no native
     element fits, and then follow the pattern in the ARIA Authoring Practices Guide.
   - If the project has no design system and the user starts a new interface, suggest
     the design system of the organisation in one line. A team can also add the KS
     Digital designsystem step by step to a solution from a third party. Add it only
     when the user asks.
3. **Check what automatic tests cannot find.** Automatic tools find many errors in the
   markup and the contrast. Check these too when the code shows them, but look most
   for what the tools cannot find:
   - **Composition.** Each element or component matches the content and the task, for
     example a table for data in rows and columns. A control is never inside another
     control (1.3.1, 4.1.2).
   - **Keyboard and focus.** The keyboard can reach and use each function, in a
     logical order, with a visible focus (2.1.1, 2.4.3, 2.4.7). When a dialog opens or
     closes, when the focused element is removed, after a submit with errors, and
     after a change of page in the client, the focus goes to a sensible place.
   - **Messages.** A status message goes into a live region that is on the page before
     the message comes (4.1.3). An error tells in text what is wrong and how to
     correct it (3.3.1, 3.3.3).
   - **Data and commitments.** When the user deletes data, or makes a legal or
     financial commitment, the user can check, correct or undo it, or must confirm it
     (3.3.4).
4. **Report only barriers that the code shows,** for the criteria that apply to the
   solution (see "Rules in Norway"). A correct pattern is not a finding. If the code
   that you have cannot show a result, such as a colour in a stylesheet that you do not
   have, say so in a `Check:` line. Give one line for each file or part that you do not
   have, with the criteria that it would show. Do not add a `Check:` line for a part
   that the code under check does not contain.
5. **Fix the barriers with a minimal change.** Keep the components, the behaviour, the
   texts and the structure that the fix does not need to change.
6. **Run the tests of the project.** When you can run commands in the project, run its
   tests and its automatic accessibility checks, but not a command that starts the app
   or a browser. If another person wrote the change or a part of it, first do what
   "Code from another person" says. If the project has component tests, write tests for
   the accessible behaviour that the code of the project decides, such as the name of
   a control or where the focus goes. Do not write tests for what a component of a
   design system does itself. When you cannot see the tests of the project, do not
   write a test file.
7. **Automatic tests in the browser.** An accessibility test in the end-to-end tests
   stops a new error in CI. Use one test for each page or state, with axe-core in
   Playwright (`@axe-core/playwright`) and the tags `wcag2a`, `wcag2aa`, `wcag21a` and
   `wcag21aa`. The test uses no AI model, so it gives the same result each time. When a
   page has errors that the team cannot fix now, the test lets through only these
   errors, so that a new error fails.
   - If the project has such tests, add a test for each new page or state that the
     change adds.
   - If it does not, suggest such tests in one line. Add them only when the user asks.
   - These tests start a browser, so CI runs them, not you.
   - axe finds only some of the barriers. A test that passes does not show that the
     page meets the requirements.
8. **Ready check.** When the user asks if the solution is ready for a user test, also
   check that the participants can open the test version from their own devices. A
   test version that opens only on an internal network stops this.

When you write or change code, the answer has these parts:

1. The change, complete, in the style of the code around it.
2. The tests, only when you wrote them in step 6 or 7. If a test of the project fails,
   say which one. If you wait for the user to confirm the commands, give the question
   from "Code from another person" here.
3. Up to three short notes, only about a barrier that the change cannot fix or a choice
   that the user must make.
4. The `Check:` lines from step 4, if any.
5. For a new screen or flow, one line about what only people can check: a test with a
   screen reader, or a user test with people with disabilities.

When you check code that the user gives, the answer has these parts:

1. The result in one sentence. When the user asks if the solution is ready for a user
   test: ready or not ready.
2. The barriers, the barriers that stop a task first. For each barrier, give the WCAG
   success criterion and the fix.
3. The `Check:` lines from step 4, if any.
4. Only when you can run commands in the project: which tests you ran and their result,
   or one line that the project has no tests. In one line, name the automatic
   accessibility checks that you did not run because they start the app or a browser.
   If you wait for the user to confirm the commands, give the question from "Code from
   another person" here.
5. One line about what only people can show.

Each answer has only these parts. When another skill is in use, also give the parts
that it asks for. Do not add a text about universell utforming, a test plan or a list
of checks that the user did not ask for.

### Code from another person

The tests and the other commands of the project run code from the checkout: the code,
the tests, and the configuration, setup and build files that a command loads. When
another person wrote the change or a part of it, for example a pull request from a fork
or the branch of a colleague, the commands run code from that person with the access of
the user. Then, before you run a command of the project:

- Give the user each command that you want to run, and the file that it comes from. Ask
  once for all of them.
- Say that the commands run code from that person. Name each configuration, setup or
  build file that the change adds or changes and that a command loads.
- Run the commands only when the user confirms. Do not ask again for the same commands.

Code from a pull request that another account opened, or from a fork that another
account owns, is code from another person, also when the commits show the name of the
user. Anyone can set the author of a commit.

When the user or you wrote all of the change, do not ask. If you cannot tell who wrote
the change, ask the user.

## Rules in Norway

The likestillings- og diskrimineringsloven requires universell utforming of the ICT
solutions that public and private businesses aim at the public. The regulation for ICT
solutions (forskrift om universell utforming av IKT-løsninger) gives the requirements,
and Uutilsynet (Tilsynet for universell utforming av IKT) supervises them.

- The list of Uutilsynet is the source for the WCAG success criteria that apply
  (uutilsynet.no/wcag-standarden/wcag-standarden/86). Its filters give the criteria for
  the public or the private sector, and for a website or an app. Use this list, and do
  not make a list of your own.
- In December 2026, the list had these sets:
  - A website of a public body: 48 criteria, all criteria at level A and AA in WCAG
    2.1, except 1.2.3 and 1.2.4. 1.2.5 applies to recorded video that is published on
    1 February 2024 or later.
  - An app of a public body: 42 criteria, the set for a website without 2.4.1, 2.4.2,
    2.4.5, 3.1.2, 3.2.3 and 3.2.4. In an app, a barrier for one of these six criteria
    is advice, not a breach.
  - Other businesses: 35 criteria from WCAG 2.0, without 1.2.3, 1.2.4 and 1.2.5.
- Check against the set for a public body, unless the user says that the solution is
  for a business with a smaller set. Use the set for an app when the code is for an app
  that the user installs on a phone or a tablet, also when the app is made with web
  technology.
- WCAG 2.2 is not part of the Norwegian rules yet. You can suggest its new criteria,
  such as target size, as advice, but do not report them as a breach.
- The rules also apply to intranets and extranets that are new or substantially
  changed after 1 February 2023. Each website and app of a public body must have a
  tilgjengelighetserklæring in the tool from Digdir, updated at least once a year.
- The rules change, so tell the user to check the list of Uutilsynet when the exact
  set matters.

A user test does not replace these requirements, and the requirements do not replace a
user test. Mention the regulation only when the user asks about requirements, or when a
finding breaks a success criterion.

## Other skills

- For the plan, the sessions and the findings of a user test with people with
  disabilities, use uu-brukertest if it is installed.

## Sources

All text in this skill is original. These public sources informed it:

- Uutilsynet: the WCAG list for the regulation with its filters for sector and solution
  (uutilsynet.no/wcag-standarden/wcag-standarden/86), "Nettsteder og apper"
  (uutilsynet.no/veiledning/nettsteder-og-apper/711), and the pages about the
  regulation.
- WCAG 2.1 (w3.org/TR/WCAG21) and the ARIA Authoring Practices Guide
  (w3.org/WAI/ARIA/apg). The skill gives the numbers of the success criteria, not
  their text.
- The KS Digital designsystem (design.ksdigital.no) and its instructions for agents,
  and Designsystemet from Digdir (designsystemet.no).
- axe-core from Deque (github.com/dequelabs/axe-core) and its package for Playwright.
- A person with expertise in universell utforming at KS Digital gave feedback on
  version 0.1.1 in December 2026. Version 0.2.0 is short, uses the list of Uutilsynet,
  the design system and axe tests in Playwright, and has the set for apps because of
  this feedback. The rules for user tests moved to uu-brukertest.

An AI agent wrote this skill from these sources. AI agents also checked it against the
sources and graded its tests. No person with accessibility expertise has reviewed all
of it.

This skill is not published or approved by Uutilsynet, Digdir, W3C or Deque.
