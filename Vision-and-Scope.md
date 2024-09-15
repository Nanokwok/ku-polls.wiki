# KU Polls Vision and Scope

Author:  Atikarn Kruaykriangkrai <br />
Revised: 20-8-2024

## Background

KU staff and students often want to conduct polls or surveys
within KU, or within an organization or group at KU.
The polls or surveys provide input for making decisions,
planning events, learning others' preferences, and feedback
such an evalution form for an event.

The most common poll or survey questions are multiple choice, 
where the respondant selects a choice from a list of choices.
Other common formats are ratings such as 1 to 5, and short answer items.

### Stakeholders and Their Interests

| **Stakeholder**      | **Goal or Needs**                                                                           |
|----------------------|---------------------------------------------------------------------------------------------|
| Event Organizer      | Easy way to get custom user feedback on an event.                                            |
| Student Groups       | Query members' preferences or opinions, see ongoing results.                                 |
| Poll Respondent      | Find and respond to a poll quickly, have my identity protected, see a summary of how others have responded. |
| Event Participant    | See how everyone responds to a poll about the event.                                         |


## Vision

For the KU community
who want to conduct surveys and polls within the community,
and who may wish to specify start/end dates for a survey or poll,
our product is an easy to use web application that 
provides ability to submit a choice on poll items,
and view or modify one's choice any time during a polling period.

Our product provides a simple web interface for creating polls,
responding to polls, and allows everyone to see the results 
of a poll or survey.

## Additional Detail

The opening and closing dates for each poll/survey question are optional.  
A question is not visible to web visiters before the opening date,
and responding or modifying an existing response is not allowed after
the closing date, but the poll/survey and results can be 
viewed after the closing date.

## Alternative Solutions

There are other free and paid web-based applications for conducting polls and surveys as described in the [Background](#background).
Two such products are:

* Google Forms - has several types of survey items including multiple choice, matrix, short answer, and free-form long answer. The form owner can manually enable/disable collecting responses and limit the scope to a Google organization (only for G-Suite customers), but cannot specify start/end dates.

* Survey Monkey - has several types of survey items and limit poll dates, but free version has many limitations.

## Main Features
1. User Authentication: Allow students to log in using their university credentials.
2. Create Polls: Authorized users can create new polls with multiple-choice questions.
3. Vote on Polls: Authenticated users can vote on active polls.
4. View Results: Users can view poll results in real-time, displayed as percentages and graphical charts.
5. Poll Scheduling: Set start and end dates for polls to control their availability.
6. Admin Dashboard: Administrators can manage polls, users, and view detailed analytics.

## Optional Features For Staged Release
1. Email Notifications: Send alerts to users about new polls or reminders for polls closing soon.
2. Mobile Responsiveness: Optimize the application for mobile devices.
3. Comment Section: Allow users to discuss polls in a moderated comment section.
4. Poll Categories: Organize polls into different categories (e.g., academic, extracurricular, campus services).
5. Data Export: Allow administrators to export poll data in various formats (CSV, PDF).
6. Multi-language Support: Implement support for multiple languages, starting with Thai and English.

## Features Not To Be Implemented
1. Integration with Social Media: To maintain privacy and focus on internal university matters.
2. Monetary Transactions: This platform will not handle any financial operations.
3. External User Registration: Only KU students and staff will be allowed to participate.
4. Real-time Chat: The focus is on polling, not real-time communication.

## References
1. [Django Documentation](https://docs.djangoproject.com/)
2. [Python Official Documentation](https://docs.python.org/)