## Functional Requirements

1. Multi-choice poll questions with customizable polling periods.
2. Authenticated users can respond during the polling period.
3. Users can view and modify their responses within the polling period.
4. Response submissions and modifications locked after poll end date.
5. Poll questions hidden before start date.
6. Results viewable by all after start date; voting restricted to authorized users.
7. Optional KU login restriction for voting.
8. Portable application with simple installation.

## Nonfunctional Requirements

1. **Performance**: The system should handle at least 50 concurrent users with minimal delays.
2. **Security**: 
   - Poll responses should be stored securely.
   - User identity must be protected for anonymous responses.
3. **Scalability**: The system should support an increasing number of polls and users without performance issues.
4. **Usability**: The interface should be simple and easy to use, requiring no training for organizers or respondents.
