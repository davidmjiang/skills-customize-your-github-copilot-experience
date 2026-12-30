# 📘 Assignment: Advanced Python Data Structures

## 🎯 Objective

Students will use lists, tuples, dictionaries, and sets together to organize, iterate over, and analyze nested data.

## 📝 Tasks

### 🛠️ Build a Nested Data Model

#### Description
Create a Python program that represents a small collection of courses. Each course should contain a name, a tuple of instructor names, a set of enrolled student IDs, and a list of lesson dictionaries.

#### Requirements
Completed program should:

- Store at least three courses in a list.
- Use tuples for immutable instructor names.
- Use sets for unique student IDs.
- Use dictionaries for individual lessons with fields such as `title`, `duration`, and `completed`.
- Include at least one course with a nested list of lesson dictionaries.

### 🛠️ Traverse and Analyze Nested Data

#### Description
Iterate through the nested course data to answer questions about enrollment and lesson completion.

#### Requirements
Completed program should:

- Iterate through courses, lessons, and student IDs using appropriate loops.
- Calculate and display the total number of lessons across all courses.
- Calculate and display the number of completed lessons.
- Find and display the course with the highest number of enrolled students.
- Avoid duplicate student IDs when calculating enrollment totals.

### 🛠️ Filter and Transform Course Data

#### Description
Build functions that filter courses and produce a summarized report from nested data.

#### Requirements
Completed program should:

- Define a function that returns courses containing a specified lesson topic.
- Define a function that returns a summary dictionary containing `course_name`, `student_count`, `lesson_count`, and `completed_count`.
- Include input validation for missing or invalid course fields.
- Explain in comments or a short output message why a set, tuple, list, or dictionary was chosen for each part of the data model.
- Print a final report that demonstrates the functions working with the nested data.
