1. Goal:
- Create a desktop application in Java for converting and managing syllabus documents.
- Utilize Java and JavaFX for cross-platform compatibility and a modern user interface.
- Ensure simplicity of deployment by relying on the Java Runtime Environment (JRE).

2. Application Overview:
- Targets educators and school administrators.
- Converts diverse syllabus data into a unified JSON format.
- Implements version control with user justifications for modifications.
- Enables the examination and comparison of stored JSON files.
-User-friendly design for ease of use without specialized training.

3. Basic Requirements:
- Detect and manage update reasoning.
- Store syllabus files with a versioning system.
- Capture/display the date and time of updates.
- Utilize GSON package for converting syllabus data to JSON.

4. Classes:
- Activity, Competency, EnglishSyllabus, FirstScene, Lecture, Lesson, ListVersion, SyllabusVersioning, TurkishSyllabus, ViewVersion, workLoad, Difference, Comparator.
- Classes represent various components of the application, including curriculum information, versioning, and graphical interfaces.

5. Tests:
- Syllabus Comparator: Tests the findDifferences method in the Comparator class.
 Verifies the consistent identification of differences in two curricula.
- Saving a JSON File: Tests scenarios related to saving data in JSON format.
Verifies successful file creation, error handling for invalid data, and checks for existing files.
- Viewing Syllabus: Tests the functionality of viewing syllabus details for a specific course code and version number.
Checks the correct display of syllabus information based on user input.

6. Implementation Highlights:
- The application uses JavaFX for its graphical user interface and Java for backend logic.
- Various classes represent different aspects of the curriculum, user interface, and versioning.
- Tests cover different scenarios, including curriculum comparison, JSON file saving, and syllabus viewing.

7. Overall:
- The application aims to streamline the management of syllabus documents, providing educators with a user-friendly tool for conversion, version control, and transparent record-keeping.
