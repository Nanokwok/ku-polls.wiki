## Goal
Produce a high-quality, installable app with improved functionality and automation.

## Milestones
1. Enhance poll listing functionality
2. Implement Github automation
3. Review and clean up existing code and documentation
4. Create comprehensive data fixtures
5. Conduct peer review and resolve issues
6. Create official release

## Features and Tasks

### 1. New and Revised Functionality
- Update list of polls to display all published polls, sorted from newest to oldest

### 2. Automation using Github
- Create a Github Action to automatically run unit tests
- Use Python 3.11
- Provide values for externalized variables (DEBUG, SECRET_KEY, etc.) suitable for testing
- Include a status badge in README.md

### 3. Review and Clean-up
- Review and revise poll questions and choices
- Update README.md with proper formatting and required sections
- Create Installation.md with detailed setup instructions
- Use flake8 (with flake8-docstrings) to find and fix coding issues

### 4. Create Data Fixtures
- Generate data file for Questions and Choices
- Generate data file for Votes
- Generate data file for Users

### 5. Peer Review Process
- Create a "Release Candidate" tag (v1.0.0-rc1)
- Conduct peer review and report issues
- Resolve and close all reported issues

### 6. Release Creation
- Create v1.0.0 tag and 1.0.0 Release on Github
- Include release description and issue reporting instructions

## Acceptance Criteria
1. All published polls are displayed and correctly sorted
2. Github Action successfully runs unit tests
3. README.md and Installation.md are comprehensive and well-formatted
4. Data fixtures are complete and functional
5. Peer review is conducted and all issues are addressed
6. Official 1.0.0 release is created on Github with proper documentation