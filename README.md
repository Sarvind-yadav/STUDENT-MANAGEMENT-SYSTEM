# STUDENT-MANAGEMENT-SYSTEM
STUDENT MANAGEMENT SYSTEM USING JAVA
import java.io.*;
import java.util.*;

// Student class
class Student implements Serializable {
    private String name;
    private int rollNumber;
    private String grade;
    private String course;

    public Student(String name, int rollNumber, String grade, String course) {
        this.name = name;
        this.rollNumber = rollNumber;
        this.grade = grade;
        this.course = course;
    }

    public String getName() {
        return name;
    }

    public int getRollNumber() {
        return rollNumber;
    }

    public String getGrade() {
        return grade;
    }

    public String getCourse() {
        return course;
    }

    public void setName(String name) {
        this.name = name;
    }

    public void setGrade(String grade) {
        this.grade = grade;
    }

    public void setCourse(String course) {
        this.course = course;
    }

    @Override
    public String toString() {
        return "Roll No: " + rollNumber +
               ", Name: " + name +
               ", Grade: " + grade +
               ", Course: " + course;
    }
}

// Student Management System class
public class StudentManagementSystem {
    private static ArrayList<Student> students = new ArrayList<>();
    private static final String FILE_NAME = "students.dat";

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        loadStudentsFromFile();

        int choice;
        do {
            System.out.println("\n====================================");
            System.out.println("     STUDENT MANAGEMENT SYSTEM      ");
            System.out.println("====================================");
            System.out.println("1. Add Student");
            System.out.println("2. Remove Student");
            System.out.println("3. Search Student");
            System.out.println("4. Display All Students");
            System.out.println("5. Edit Student");
            System.out.println("6. Save Students to File");
            System.out.println("7. Exit");
            System.out.print("Enter your choice: ");

            while (!sc.hasNextInt()) {
                System.out.print("Invalid input! Enter a number: ");
                sc.next();
            }
            choice = sc.nextInt();
            sc.nextLine(); // consume newline

            switch (choice) {
                case 1:
                    addStudent(sc);
                    break;
                case 2:
                    removeStudent(sc);
                    break;
                case 3:
                    searchStudent(sc);
                    break;
                case 4:
                    displayAllStudents();
                    break;
                case 5:
                    editStudent(sc);
                    break;
                case 6:
                    saveStudentsToFile();
                    break;
                case 7:
                    saveStudentsToFile();
                    System.out.println("Exiting... Data saved successfully.");
                    break;
                default:
                    System.out.println("Invalid choice! Please try again.");
            }

        } while (choice != 7);

        sc.close();
    }

    // Add Student
    private static void addStudent(Scanner sc) {
        System.out.print("Enter Student Name: ");
        String name = sc.nextLine().trim();

        if (name.isEmpty()) {
            System.out.println("Name cannot be empty!");
            return;
        }

        System.out.print("Enter Roll Number: ");
        while (!sc.hasNextInt()) {
            System.out.print("Invalid input! Enter a valid roll number: ");
            sc.next();
        }
        int rollNumber = sc.nextInt();
        sc.nextLine();

        if (findStudentByRoll(rollNumber) != null) {
            System.out.println("Student with this Roll Number already exists!");
            return;
        }

        System.out.print("Enter Grade: ");
        String grade = sc.nextLine().trim();

        if (grade.isEmpty()) {
            System.out.println("Grade cannot be empty!");
            return;
        }

        System.out.print("Enter Course: ");
        String course = sc.nextLine().trim();

        if (course.isEmpty()) {
            System.out.println("Course cannot be empty!");
            return;
        }

        students.add(new Student(name, rollNumber, grade, course));
        System.out.println("Student added successfully!");
    }

    // Remove Student
    private static void removeStudent(Scanner sc) {
        System.out.print("Enter Roll Number to remove: ");
        int rollNumber = sc.nextInt();

        Student student = findStudentByRoll(rollNumber);
        if (student != null) {
            students.remove(student);
            System.out.println("Student removed successfully!");
        } else {
            System.out.println("Student not found!");
        }
    }

    // Search Student
    private static void searchStudent(Scanner sc) {
        System.out.print("Enter Roll Number to search: ");
        int rollNumber = sc.nextInt();

        Student student = findStudentByRoll(rollNumber);
        if (student != null) {
            System.out.println("Student Found:");
            System.out.println(student);
        } else {
            System.out.println("Student not found!");
        }
    }

    // Display All Students
    private static void displayAllStudents() {
        if (students.isEmpty()) {
            System.out.println("No students found!");
            return;
        }

        System.out.println("\n--- Student List ---");
        for (Student student : students) {
            System.out.println(student);
        }
    }

    // Edit Student
    private static void editStudent(Scanner sc) {
        System.out.print("Enter Roll Number to edit: ");
        int rollNumber = sc.nextInt();
        sc.nextLine();

        Student student = findStudentByRoll(rollNumber);
        if (student != null) {
            System.out.print("Enter New Name: ");
            String newName = sc.nextLine().trim();

            System.out.print("Enter New Grade: ");
            String newGrade = sc.nextLine().trim();

            System.out.print("Enter New Course: ");
            String newCourse = sc.nextLine().trim();

            if (!newName.isEmpty()) student.setName(newName);
            if (!newGrade.isEmpty()) student.setGrade(newGrade);
            if (!newCourse.isEmpty()) student.setCourse(newCourse);

            System.out.println("Student details updated successfully!");
        } else {
            System.out.println("Student not found!");
        }
    }

    // Find Student by Roll Number
    private static Student findStudentByRoll(int rollNumber) {
        for (Student student : students) {
            if (student.getRollNumber() == rollNumber) {
                return student;
            }
        }
        return null;
    }

    // Save Students to File
    private static void saveStudentsToFile() {
        try (ObjectOutputStream oos = new ObjectOutputStream(new FileOutputStream(FILE_NAME))) {
            oos.writeObject(students);
            System.out.println("Student data saved to file successfully!");
        } catch (IOException e) {
            System.out.println("Error saving student data: " + e.getMessage());
        }
    }

    // Load Students from File
    @SuppressWarnings("unchecked")
    private static void loadStudentsFromFile() {
        try (ObjectInputStream ois = new ObjectInputStream(new FileInputStream(FILE_NAME))) {
            students = (ArrayList<Student>) ois.readObject();
            System.out.println("Student data loaded successfully!");
        } catch (FileNotFoundException e) {
            System.out.println("No existing student data found. Starting fresh.");
        } catch (IOException | ClassNotFoundException e) {
            System.out.println("Error loading student data: " + e.getMessage());
        }
    }
}
