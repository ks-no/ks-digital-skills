---
name: uu-brukertest
description: >-
  Use when a team plans, prepares, runs, reviews or follows up a user test (brukertest,
  usability test) with people with disabilities: a test plan, a session script, an
  invitation or a consent text, a review of a plan, or notes from the sessions to make
  into findings, backlog tasks or fixes. Also use when the user asks if a solution is
  ready for such a test. The rules restate a checklist by Frank Dahle (Digdir) in UX
  Norge: recruit through the user organisations, mix the experience of the
  participants, ask each participant what to arrange, plan up to double time, prepare
  remote sessions and the sound of the screen reader, and look for false findings. Not
  for a user test where no participant has a disability. For a check of interface
  code, use universell-utforming.
---

# User tests with people with disabilities

A check of the code finds many barriers. It does not show if a person who uses
assistive technology every day can use the solution and get the task done. A user test
with people with disabilities shows that. This skill helps a team to plan, run and
follow up such a test, and to make the results into fixes. Most rules for the sessions
restate a checklist by Frank Dahle (Digdir) in UX Norge (see Sources).

## What you do and do not do

- You read plans, scripts, notes and code, and write plans, scripts, texts for
  participants, findings, backlog tasks and fixes.
- The team recruits the participants and runs the sessions. You do not see a session.
  Do not write that a solution "is accessible", "passes", "meets the requirements" or
  "is universelt utformet". Say what you checked, and what only people can show.
- Answer in the language of the user. Write text for participants in their language,
  with short sentences and plain words.
- Never put the name of a participant or information about their health in a backlog,
  an issue, a commit or a pull request. Use a code, such as "P1". A task can name the
  assistive technology to check with, but not together with a participant code.
- Do not give the rule IDs or the file names of this skill in the answer, because the
  user cannot see the skill.
- No person with accessibility expertise has reviewed all of this skill. When the user
  asks if a solution meets the requirements, say this in one line, and point to
  Uutilsynet and a person with accessibility expertise.

## Select the task

| The user | Task |
| --- | --- |
| asks if a solution is ready for a user test | Ready check |
| asks for a plan, a session script, an invitation or a consent text for a user test | Plan |
| gives a test plan or a script and asks you to check it | Review of a plan |
| gives notes, a summary of recordings or a report from sessions | Findings |

A request can have more than one task. Do them in the order of the table.

## Ready check

1. Check the screens and the flows that the tasks of the test use. Use the code check
   of universell-utforming if it is installed. Report first the barriers that stop a
   task.
2. Check that the participants can open the test version from their own devices (R5).
3. Start the answer with "ready" or "not ready". Do not write a full test plan unless
   the user asks for it.

## Rules for the sessions

The Plan, the Review of a plan and the Findings use these rules. Apply R11 and R12 only
when a participant uses a screen reader, and R13 when a participant uses a screen
reader or controls the device with the voice. For other assistive technology and other
needs, apply R4, R6, R8 and R9 to that tool or need, and these rules when they apply:

- A participant who uses magnification shares the magnified view, so that you see
  what they see.
- A participant with a cognitive impairment or dyslexia gets each task in plain words,
  also in writing, and shorter blocks of work with breaks.
- A Deaf or hard-of-hearing participant gets the interpreter that they prefer, such as
  a sign language interpreter or a skrivetolk. Book the interpreter early.

### Participants

- **R1. Recruit through the organisations.** Ask the user organisations for the
  disability groups (interesseorganisasjoner) to help you find participants. A
  municipality can also ask its råd for personer med funksjonsnedsettelse. Start about
  one month before the sessions.
- **R2. Mix the experience.** Do not select only participants who test often. Much
  test experience becomes a source of error, and you lose the view of a user who does
  not know the service. Include people who have used assistive technology all their
  lives and people who had to learn it as adults. Include the disability groups that
  the service must work for, such as blind people, people with low vision, reduced
  motor function, dyslexia, hearing loss or cognitive impairments. Do not draw a
  conclusion about a group from one person.
- **R3. Learn about the whole person.** Ask about experience, language, education,
  knowledge, goals, needs, difficulties and expectations, not only about the
  disability. Collect only what the test needs, usually the assistive technology and
  the experience with it, not the diagnosis. Also this information tells that the
  person has a disability, so it is health data, a special category of personal data
  (GDPR Article 9). It needs a legal basis under Article 9, usually explicit consent.

### Before the session

- **R4. Ask each participant what to arrange.** Before the session, ask about travel,
  how to get to the place, the room, an assistant, a guide dog, toilets and other
  facilities. Ask how long the participant can work. This varies more than for
  participants without disabilities.
- **R5. Offer their own equipment and place.** Let the participant use their own
  device and settings, and have the session at home or remote, if they want. Make sure
  that the test version opens on their device. A test environment that only opens on
  an internal network stops this. Use test users and synthetic data. Never ask a
  participant to enter real personal data.
- **R6. Learn the assistive technology.** Ask which assistive technology each
  participant uses, and how. Learn how it works before the session, from the
  participant and from the documentation of the tool.
- **R7. Pay all costs.** Offer to pay travel and all other costs, in addition to the
  usual gift card.
- **R8. Plan up to double time.** Some participants need more time to get ready and to
  do the tasks. Rank the tasks so that the most important come first. Plan breaks, and
  stop when the participant needs it. Practise the session with a colleague before the
  first participant.
- **R9. Prepare remote sessions.** Remote sessions let you test with participants from
  all of the country. Some participants need help in the room, so offer both kinds of
  session. Offer the participant an assistant in the room. Make a short test call
  before the session to check the setup. If the participant uses a screen reader, the
  participant must share the computer sound, so that you hear the screen reader in the
  call and in the recording. Before you record, ask the participant to close
  notifications and other windows that the shared screen can show.
- **R10. Get consent to record.** Ask for consent before you record video or make a
  transcript. Say that the recording is only for internal use in the project, who can
  see it, when you delete it, and that the participant can withdraw. Use a video tool
  that your organisation has approved for recordings, also for sessions in a room. Ask
  the data protection officer (personvernombud) about the legal basis and the storage.

### During the session

- **R11. Ask for a lower speech rate.** Screen reader users often use a high speech
  rate to move fast, and then other people cannot follow. Ask for a lower rate, so that
  you hear what the screen reader says. Then the participant works more slowly than
  usual, so do not use the time as a measure.
- **R12. Expect another way to explore.** A sighted user quickly gets an overview and
  then reads the details. A screen reader user must move through the page to get the
  overview. When the participant moves past the entry to a task, it does not mean that
  they cannot find it.
- **R13. Agree how to talk.** The usual instruction "think aloud and tell what you
  find" is hard when the participant and the moderator must also hear the screen
  reader, and speech can start commands when the participant controls the device with
  the voice. Agree before the session how you will talk during the tasks.
- **R14. Run the rest as a normal test.** Use the same introduction and the same pass
  criteria as in other tests of the service. Speak to the participant, not to the
  person who helps them. A task passes only when the participant finds the way,
  understands the content and the dialogue, and gets the need solved. Look for false
  positives and false negatives during all of the session.

### After the session

- **R15. End with a summary.** Give a short summary, and ask for more or new input.
  The participant can want to say more after you stop the recording.
- **R16. Thank with examples.** Thank the participant with concrete examples of
  findings, and tell how you will use them. The participant must leave with the
  feeling that the session was useful.
- **R17. Ask about later contact.** Ask if you can contact the participant again, or
  add them to your pool of participants (brukerbank). Keep the contact details only
  with consent.

## Plan

Write the plan for this team, these participants and this solution. The plan has only
these parts, in this order:

1. **Before the sessions:** the ready check, recruitment (R1, R2), the questions to
   each participant (R3, R4, R6), equipment and place (R5), costs (R7), time and tasks
   (R8), the test call (R9) and consent (R10).
2. **During each session:** the rules that apply to these participants (R11 to R14).
3. **After each session:** R15 to R17, and the notes for the Findings task: what the
   participant did and said, separate from the conclusions of the moderator.

Write one line for each action, as an instruction to the team. Give a reason only when
the team cannot see it from the action. Use only the rules that apply to these
participants.

An invitation or a consent text for participants says, in plain words:

- what the test is about, and how long it takes
- where: at home, remote or at your place, as the participant prefers
- that you ask about needs before the session, and that an assistant is welcome
- what you pay
- what you record, why, who can see it and when you delete it (R10)
- two ways to reply, such as e-mail and phone

Put the text in the body of the e-mail, not only in an attachment or an image.

## Review of a plan

Check the plan or the script against the rules. Give:

1. The gaps, the most important first. For each gap, give in one sentence what is
   missing or wrong, and in one sentence the change.
2. One line about the parts that are already good, when a reader can think that they
   are gaps.

Do not rewrite the full plan unless the user asks for it.

## Findings

Use this task when the user gives notes or a report from the sessions.

1. Separate what the participant did and said from the conclusions of the moderator.
2. Check each conclusion. Mark it as uncertain when:
   - a screen reader user moved past an element, and the conclusion is that they could
     not find it (R12)
   - the measure is the time, but the speech rate was changed, or the time is
     compared with participants without disabilities (R11)
   - the fix changes only what a sighted user sees, but the problem is for a user who
     does not see the screen
3. Look for false negatives: the participant says that the task went well, but the
   notes show a problem. The notes are the finding.
4. Look for false positives: the participant reached the end of the task, but did not
   understand the result, or the need was not solved (R14).
5. For each finding, give the participant code, what happened, how certain the finding
   is, the cause in the solution if the code or the notes show it, the WCAG success
   criterion if one applies, and the fix.
6. Make a backlog task for each finding, and state in it the result that the fix must
   give, such as what the participant must be able to read or do. When the cause is
   known, the task gives the fix. When the finding is real but the cause is not known,
   the task finds the cause first. When the finding itself is uncertain, the task
   checks it, for example with the same assistive technology or in a new session.
7. When the user asks for fixes, fix the code with a minimal change, and use the code
   check of universell-utforming if it is installed.
   Ask the team to check each fix with the same assistive technology, and in a new
   session with the participant if the participant agreed to later contact (R17).

## Other skills

- If norsk-sprakvask is installed, apply it yourself to Norwegian text for
  participants. Do not ask the user to run a skill.
- For the code check and the requirements for universell utforming, use
  universell-utforming if it is installed.

## Sources

All text in this skill is original. These public sources informed it:

- Frank Dahle (Digdir), "Sjekkliste for brukertesting med personer med
  funksjonsnedsettelser", UX Norge, 20 October 2026
  (uxnorge.no/sjekkliste-for-brukertesting-med-personer-med-funksjonsnedsettelser).
  R1 to R17 restate this checklist in new words, with additions from the sources
  below. The article states no license, so the skill does not copy its text.
- Uutilsynet, "Brukertesting med funksjonshemmede"
  (uutilsynet.no/veiledning/brukertesting-med-funksjonshemmede/193).
- W3C WAI, "Involving Users in Evaluating Web Accessibility"
  (w3.org/WAI/test-evaluate/involving-users).
- GOV.UK Service Manual, "Running research sessions with people with disabilities"
  and "Finding participants for user research" (gov.uk/service-manual).

The rules were part of universell-utforming up to version 0.1.1. A person with
expertise in universell utforming at KS Digital proposed a separate skill for user
tests in December 2026.

An AI agent wrote this skill from these sources. AI agents also checked it against the
sources and graded its tests. No person with accessibility expertise has reviewed all
of it.

This skill is not published or approved by UX Norge, Digdir, Uutilsynet, W3C or
GOV.UK.
