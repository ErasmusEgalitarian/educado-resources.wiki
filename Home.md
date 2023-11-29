# Central Resource Hub: Educado Guidelines

Welcome to the Educado Guidelines Central Resource Hub! This repository stands as the heart of information and collaboration for all things related to Educado, our innovative and transformative project. Here, we are committed to developing educational solutions that empower learners and educators while fostering a culture of shared knowledge.

Feel free to explore these files, contribute to our project, and be part of our vibrant community. Your input is valuable to us, and together we can shape the future of ProjectX!

# Project status and goals

### CODE_OF_CONDUCT.md

[Go to code of conduct](https://github.com/Educado-App/resources/blob/main/CODE_OF_CONDUCT.md)

We value respectful and inclusive collaboration. Our Code of Conduct sets the expectations for behavior within our community. It promotes a welcoming environment where everyone can contribute positively and engage in meaningful discussions.

### FEATURES.md

[Go to features](https://github.com/Educado-App/resources/blob/main/FEATURES.md)

This file outlines the planned core features and functionalities of the Educado Platform. It provides a comprehensive overview of what our project aims to achieve and how it stands out in its field.

### FEATURE_PROGRESS.md

[Go to feature progress](https://github.com/Educado-App/resources/blob/main/FEATURE_PROGRESS.md)

As this project is passed down from AAU CPH Software semester to semester, it is vital that the state of its features is passed on. This file describes how far along the different features' developments are.

# Implementation guidelines

These documents outline general guidelines which we ask you to follow when contributing to the project.

### API_GUIDELINES.md

[Go to API guidelines](https://github.com/Educado-App/resources/blob/main/API_GUIDELINES.md)

To keep our APIs maintainable and scalable, we have agreed to abide by a set of guidelines pertaining to e.g. the format of URLs and request methods. These guidelines are based on [Microsoft's REST API guidelines](https://github.com/microsoft/api-guidelines/blob/vNext/azure/Guidelines.md), with minor changes to tailor them to Educado's scope and purpose.

### TESTING_GUIDELINES.md

[Go to testing guidelines](https://github.com/Educado-App/resources/blob/main/TESTING_GUIDELINES.md)

To accommodate code quality and correctness, we write tests for our implementations. These tests are part of our CI/CD pipeline, in which they are a central element in our effort to avoid unintended side effects of changes. To ensure that these tests are written correctly, this document explains our different kinds of tests, and how to implement them.

# Implementation resources

These documents are meant to be used actively when developing the project. They should be used and updated as the project evolves, in order to keep 

### ISSUE_TEMPLATE.md

[Go to issue template](https://github.com/Educado-App/resources/blob/main/ISSUE_TEMPLATE.md)

When you encounter a problem, want to suggest an enhancement, or have a question, this issue template is your go-to resource. It guides you through creating structured and informative issue reports, ensuring that our team can address your concerns effectively.

### PULL_REQUEST_TEMPLATE.md

[Go to PR template](https://github.com/Educado-App/resources/blob/main/PULL_REQUEST_TEMPLATE.md)

If you're contributing code to our project, this pull request template streamlines the process. It helps you provide the necessary context about your changes, making it easier for our team to review and merge your contributions smoothly.

### ERRORS.md

[Go to error codes](https://github.com/Educado-App/resources/blob/main/ERRORS.md)

When communicating between microservice APIs, we've adopted our own Educado error codes, in the form like E0102. As our API guidelines state, error messages are part of the contracts we form when creating an API. As such, it is important to be transparent about how we communicate certain errors. Please also read the Handling Errors section of our API guidelines [here](https://github.com/Educado-App/resources/blob/main/API_GUIDELINES.md#handling-errors), to get acquainted with them.

### MODELS.md

[Go to models](https://github.com/Educado-App/resources/blob/main/MODELS.md)

This file describes all the data models we're using in our databases. As their structure and field names are used in several repositories, it is important to keep this document up to date, in order to avoid naming differences and keeping visibility high.

# Play store release

These files are used for applying to have the Educado app put up on the Google play store.

### RELEASE_NOTE

[Go to release note](https://github.com/Educado-App/resources/blob/main/RELEASE_NOTE)

### RELEASE_TEMPLATE.md

[Go to release template](https://github.com/Educado-App/resources/blob/main/RELEASE_TEMPLATE.md)

### TEST_DOCUMENTATION

[Go to test documentation](https://github.com/Educado-App/resources/blob/main/TEST_DOCUMENTATION)

# Others - should we keep/create these?

### REPO_STRUCTURE.md

[Go to Repository Structure Outline](https://github.com/Educado-App/resources/blob/main/REPO_STRUCTURE.md)

For newcomers and contributors, understanding the repository structure is crucial. This file provides insights into how the files and directories are organized, helping everyone navigate the repository and find what they're looking for efficiently.

### PULL REQUEST/MERGE GUIDE.md

[Go to Merge guide](https://github.com/Educado-App/resources/blob/main/MERGE_GUIDE.md)

A good way to create a pull request without creating a lot of merge errors, conflicts, or overriding any file. Go to dev, create a copy of that branch that you name after your feature branch but add "merge" to the end. Then merge your feature branch into it, this will probably create multiple merge conflicts, but just ignore those for now. You'll then have a lot of changes to commit, but discard every file that you didn't work on. That way, you can also discard the files you merged from another branch with dependencies, as they would have to merge them on their own. When everything unrelated is discarded, resolve what conflicts are left, and commit/push into the branch that was just created for this pull request. You can then test your code as if it was on the dev branch, and if everything works, do the pull request to dev. This way the pull request won't have any merge problems, and it's a lot cleaner pull request.

### COMPONENTS.md

[Go to components](https://github.com/Educado-App/resources/blob/main/COMPONENTS.md)