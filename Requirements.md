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
| Page | A system element containing no more than ten Student_Records. These pages are used to filter the data to manageable chunks for the user. |
| Page_Button | A button in the User_Interface representing the Page. |
| Student_Record | The data element representing a single student. |
| Student_System | The website containing the records for all students in the Student_Database.  |
| Student_Database | The complete collection of students. |
| Total_Student_Count | The total number of students in the Student_Database. |
| User_Interface | The visualization and interactivity layer of the Student_System. |
| Search | The system function that filters Student_Records to find those that match the Search_Criteria. Returns those Student_Records that provide a full or partial match on the Search_Criteria. |
| Search_Criteria | User entered parameters that the Search uses to find Student_Records. The Search function uses the following parameters: first name, last name, combination of first and last name. |

### Priority 1
1. When the user has JavaScript disabled, the Student_System shall display all Student_Records.
2. The Student_System shall display no more than ten Student_Records on the Page.
3. The student_System shall display the current Page.
4. The Student_System shall display the Page_Button for each Page in the Student_System.
5. The Student_System shall allow the user to select any Page in the Student_System.
6. When the user clicks the Page_Button, the Student_System shall display the Page in the User_Interface.

### Priority 2
4. The Student_System shall display the Total_Student_Count in the User_Interface.
5. The Student_System shall allow the user to find the Student_Record by the Search_Criteria.
6. The Search shall {return the Student_Records matching the full Search_Criteria} AND {return the Student_Records matching partial Search_Criteria}.
7. When the Search returns more than ten Student_Records, the Student_System shall display no more than ten Student_Records on the Page.
8. When the user searches for the Student_Record, the Student_System shall return any Student_Records matching the Search_Criteria.

## Constraints