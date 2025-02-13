Wiki Article: Version Control Choice for Ecliptica

Version Control System: Git & GitHub

For Ecliptica, we are using Git for version control and GitHub for remote repository hosting.

Why Git?
Git is a distributed version control system that allows developers to track changes, collaborate, and manage software efficiently.

Top 3 Reasons for Choosing Git over Other VCS Tools
 - Distributed Version Control: unlike centralized systems like SVN, Git allows each developer to have a complete local copy of the project. This enables:
    Offline Work: You can commit and branch locally before pushing changes.
    Fast Performance: Since most operations are local, Git is significantly faster.
    No Single Point of Failure: If the main server crashes, all developers still have full repositories.

 - Branching and Merging: Git makes branching incredibly easy compared to tools like Mercurial or CVS. Key benefits:
    Feature Branching: Developers can create branches for each feature or bug fix without affecting the main code.
    Safe Experimentation: You can test new ideas in an isolated branch before merging them into the main project.
    Seamless Merging: Git's merge and rebase capabilities help avoid conflicts and maintain clean commit histories.

 - Strong Community & GitHub Integration: GitHub offers a robust ecosystem for hosting, tracking, and collaborating:
    Pull Requests & Code Reviews: Easily propose changes and get feedback before merging.
    Issue Tracking & Wiki: Helps manage bugs, features, and documentation in one place.
    CI/CD Integration: Supports GitHub Actions for automated testing and deployment.

Additional Notes
While alternatives like Mercurial, SVN, and Perforce exist, Git's flexibility, speed, and community support make it the best choice for modern game development.