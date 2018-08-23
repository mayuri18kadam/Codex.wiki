1. Followed agile-scrum throughout.
2. Used Jira (http://cs5500-jira.ccs.neu.edu) to manage backlogs and store system artifacts on team102's  repository on CCIS github (http://github.ccs.neu.edu).
3. [Set up Jenkins with SonarCube](https://goo.gl/taKQfW)

### Sprint 1

**Functionality Implemented:**
1. Basic log in and logout implemented.
2. Constructed an AST for a single python file. [Refer Antlr](http://www.antlr.org/)
3. Employed a single comparison strategy using Hashmap.
4. Developed UI as wireframes.

**Environment setup done:**
1. The team can push only branches to origin and use pull-requests for all merges to master. master on origin is protected.
2. The project uses maven.
4. Work is being managed in Jira.
5. Used smart commits in git.
6. Jenkins runs on all pull-request submissions. Jenkins informs the team of build status through Slack and email.
7. Github informs the team of pull-requests via slack and email.
8. SonarQube is in the Jenkinsfile pipeline and the team can get the report.
9. System is deployed to Amazon AWS.

### Sprint 2

1. Employed a sophisticated Treemap comparison strategy.
2. Employed more than one comparison strategy on demand using strategy pattern.
3. Used more than one comparison strategy (employed Levenshtein strategy to enable for context match) and report the results of each method.
4. Used the following comparison strategies and computed an overall score using a weighted polynomial function.  to scale all algorithm's combined output   
   a. HashMap  
   b. Tree   
   c. Levenshtein  
5. Used linear regression to train the strategies mentioned above to learn the weights and to bring it to [MOSS](https://theory.stanford.edu/~aiken/moss/) as a performance standard.
6. Performed the comparison against multiple files used in two submissions.
7. UI is fully functional for the base and stretch expectations.
8. System logs activity using log4j.
9. System throws a email when error/exception occurs.

### Sprint 3

1. System works end-to-end even when the code is split in multiple files.
2. [Test Project Sets](https://github.ccs.neu.edu/cs5500/team-102/blob/master/phaseC/src/test/java/com/northeastern/msd/team102/plagiarismchecker/antlr/ast/Sprint3TestSuite.java). 
3. System reports application usage and system statistics information.