---
title: zadanko1
---
classDiagram
    User <|-- Student
    User <|-- Profesor
    Course --> Student
    Course --> Profesor

    class User {
        -firstName
        -lastName
        -address
    }

    class Student {
        -dormitory
    }

    class Profesor {
        -specialisation
    }

    class Course {
        students
        profesor
        add(student)
        remove(student)
        getAllStudents()
    }
