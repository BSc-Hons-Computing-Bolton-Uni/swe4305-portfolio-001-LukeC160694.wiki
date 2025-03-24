[Home ](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-LukeC160694/wiki)

UML Use case table 

| Use Case ID | Use Case Name           | Actor | Description                                                       | Preconditions                      | Postconditions                                | Basic Flow (Main Success Scenario)                                                                                  |
|-------------|-------------------------|--------|-------------------------------------------------------------------|-------------------------------------|-----------------------------------------------|----------------------------------------------------------------------------------------------------------------------|
| UC1         | Add Student             | Admin  | Adds a new student with ID and name                               | Admin is logged in                  | Student is added to the system                | 1. Admin selects Add Student. <br>2. System prompts for ID and name. <br>3. Admin enters details. <br>4. System confirms addition. |
| UC2         | Edit Student            | Admin  | Modifies a student's name                                         | Student exists                      | Student's name is updated                     | 1. Admin selects Edit Student. <br>2. Enters student ID. <br>3. System prompts for new name. <br>4. Admin enters name. <br>5. System confirms update. |
| UC3         | Delete Student          | Admin  | Removes a student from the system                                 | Student exists                      | Student is removed                            | 1. Admin selects Delete Student. <br>2. Enters student ID. <br>3. System confirms removal. |
| UC4         | Delete Module           | Admin  | Deletes a module from the system and all students' records        | Module exists                       | Module removed from system and student marks  | 1. Admin selects Delete Module. <br>2. Selects module. <br>3. System removes module. |
| UC5         | Input/Update Mark       | Admin  | Adds or updates a student's mark for a specific module            | Student and module exist            | Mark is recorded or updated                   | 1. Admin selects Input/Update Mark. <br>2. Enters student ID and selects module. <br>3. Enters mark. <br>4. System updates record. |
| UC6         | Display Student Grades  | Admin  | Displays all module grades for a selected student                 | Student exists                      | Grades displayed on screen                    | 1. Admin selects Display Grades. <br>2. Enters student ID. <br>3. System displays module marks and grades. |
| UC7         | View Module Statistics  | Admin  | Displays mean, min, and max for a selected module                 | Module exists and has marks         | Statistics shown                              | 1. Admin selects Module Statistics. <br>2. Selects module. <br>3. System shows statistics. |
| UC8         | View Grade Profile      | Admin  | Displays percentage breakdown of grades (A-F) for a module        | Module exists and has marks         | Grade profile chart/summary shown             | 1. Admin selects Grade Profile. <br>2. Selects module. <br>3. System shows breakdown by grade. |

UML Use case diagram

![RO_DIiKm48NtynJ3NUdYuXl8lQ28Yu9GV82XCvPWafPaiYZYkziVGqb85bcSxymatoqg1KtE0j2WKy0xE-C1WWnAVhI2bruJYrViA7p7zVOqYjk2Veagxe8_WEjv](https://github.com/user-attachments/assets/4b549b1b-b88e-4ed2-8e18-3d75c2fee226)



UML Class diagram

![a modules SetString](https://github.com/user-attachments/assets/210ec1e8-c6c5-4818-95ca-a64415e8f047)

Black Box Testing Table 

### ✅ Black Box Test Cases

| Test Case ID | Description                  | Input                                       | Expected Output            | Pass Criteria                                       |
|--------------|------------------------------|---------------------------------------------|----------------------------|-----------------------------------------------------|
| TC01         | Add a student                | ID: S001, Name: Alice                        | Student added.             | Student exists in list with correct ID and name     |
| TC02         | Edit student name            | ID: S001, New Name: Alice Smith             | Student updated.           | Student name is updated                             |
| TC03         | Delete student               | ID: S001                                    | Student removed.           | Student no longer in list                           |
| TC04         | Input valid mark for module  | ID: S002, Module: COM4301, Mark: 85         | Mark updated.              | Module and mark recorded                            |
| TC05         | Input invalid mark           | ID: S002, Module: COM4301, Mark: 150        | Invalid mark               | Mark is not recorded                                |
| TC06         | Delete a module              | Module: COM4301                              | Module deleted.            | Module removed from all students                    |
| TC07         | Display grades for student   | ID: S002                                    | List of module grades      | Grades shown for all modules                        |
| TC08         | View module statistics       | Module: COM4301                              | Mean, Min, Max displayed   | Statistics are accurate                             |
| TC09         | View grade profile           | Module: COM4301                              | Percentage of grades A-F   | Profile percentages are correct                     |
| TC10         | Select invalid module        | Input: 99 (invalid choice)                  | Invalid selection.         | No module selected                                  |

