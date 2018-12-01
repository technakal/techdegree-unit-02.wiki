# Requirements

## User Stories
1. As a user, I can see ten students at a time so that I am not overwhelmed by information.
2. As a user, I can click a button to load a different page of users so that I can find who I'm looking for, even if they're not in the first page.
3. As a user, I can see a how many pages of users are in the database, so I know how many pages I might have to go through.
4. As a user, I can see a total count of the number of users in the set, so that I know how many students there are.
5. As a student, I can search for a user by first name, by last name, or by a partial match on either first name or last name, so that I can easily locate the student record I want to view.
6 As a user who doesn't like dynamic websites, I can access the full roster of students so that I can still find what I'm looking for.

## Functional Requirements
## Glossary

| Name | Description |
| ---- | ----------- |
| No_Records_Message | A Student_System message used when no Student_Records are available for display. "Sorry! No students found!" |
| Page | A system element containing no more than ten Student_Records. These pages are used to filter the data to manageable chunks for the user. |
| Page_Button | A button in the User_Interface representing the Page. |
| Search | The system function that filters Student_Records to find those that match the Search_Criteria. Returns those Student_Records that provide a full or partial match on the Search_Criteria. |
| Search_Criteria | User entered parameters that the Search uses to find Student_Records. The Search function uses the following parameters: first name, last name, combination of first and last name, or email. |
| Search_Input | The data collection element that allows users to input the Search_Criteria and trigger the Search. |
| Search_Results | The Student_Records, organized into Pages, that result from the Search. |
| Student_Record | The data element representing a single student. |
| Student_System | The website containing the records for all students in the Student_Database.  |
| Student_Database | The complete collection of students. |
| Total_Student_Count | The total number of students in the Student_Database. |
| User_Interface | The visualization and interactivity layer of the Student_System. |

### Priority 1
1. When the user has JavaScript disabled, the Student_System shall display all Student_Records.
2. The Student_System shall display no more than ten Student_Records on the Page.
3. The student_System shall display the current Page.
4. The Student_System shall display the Page_Button for each Page in the Student_System.
5. The Student_System shall allow the user to select any Page in the Student_System.
6. When the user clicks the Page_Button, the Student_System shall display the Page in the User_Interface.
7. When no Student_Records are available, the Student_System shall display the No_Records_Message.

### Priority 2
8. The Student_System shall allow the user to find the Student_Record by the Search_Criteria.
9. The Search shall {return the Student_Records matching the full Search_Criteria} AND {return the Student_Records matching partial Search_Criteria}.
10. When the user enters a character in the Search_Input, the Student_System shall trigger the Search.
11. When the Search returns more than ten Student_Records, the Student_System shall display no more than ten Student_Records on the Page.
12. When the Search returns more than ten Student_Records, the Student_System shall display the Page_Button for each Page in the Search_Results.
13. When the Search returns no Student_Records, the Student_System shall display the No_Records_Message in the User_Interface.

### Priority 3
14. The Student_System shall display the Total_Student_Count in the User_Interface.

## Constraints
1. The Student_System uses plain JavaScript.
2. When the user doesn't have JavaScript available, the Student_System renders without problem.
3. When the user doesn't have JavaScript available, the Student_System doesn't render any features that depend on JavaScript.
4. The Student_System uses no inline JavaScript.