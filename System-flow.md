**Flow of the system:**
1. User logs into the system. The user can be an Admin, Professor or student. 
2. Professor/Student user have to register first.
3. Admin approves any new registering request by a Professor, only then the Professor has access to navigate to create new courses and homework directories for students.
4. Student registers to a course.
5. Student uploads homework in the directory created by the Professor for the specific course.
6. Every homework submission is considered as final for a given student and the selected course.
7. Professor can check for plagiarism by comparing a Student’s submission with others, provided that atleast 2 students have submitted the homework, otherwise there is nothing to compare against.
8. At the check plagiarism page, Professor has option to choose from 4 different strategies:  
   a. Identifier/Function renaming  
   b. Structure match  
   c. Context match  
   d. All: Machine learning approach that scales our algorithms upto the standard MOSS implementation and generates a cumulative percentage similarity.  
9. 'Check Plagiarism' button is present next to each student's homework submission. On clicking of this button, a report summary is generated which displays the current student's plagiarism detected percentage match, with all other students same homework submission.
10. On this report summary page, 'Details' button shows actual textual difference. The content that is associated with plagiarism is highlighted in red.
11. The reports page can be sorted on each column. The cases that match > 70% are highlighted in red. Those that match between 50 and 70% are in yellow. Rest are highlighted in green.
12. Usage statistics page for a Professor displays statistics of the various plagiarism detection runs performed.
13. Admin can approve a Professor.
14. Admin can view Usage statistics which displays plagiarism cases run by all Professors.
15. Admin can also view System statistics which gives information about the system health, git and latest release information.