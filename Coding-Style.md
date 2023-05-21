[Coding Style.pdf](https://github.com/Electricaz/SWE-555-Project/files/11486910/Coding.Style.pdf)

**Easier to follow Coding Style is in above link.**






## **Abstract**

This document aims to provide an overview of the coding style and organization used in Arduino and ESP32 projects.
It shows the coding conventions, maintaining a clear structure, and organizing code into logical sections. By adhering to these best practices, developers can create code that is easy to read, understand, and maintain.

## **Coding Style**

The provided code adheres to a well-structured and organized coding style, which can be outlined as follows:
1. Libraries are incorporated at the beginning of the code, with each library on a distinct line.
2. Constants are designated using uppercase letters accompanied by underscores for separation.
3. Global variables are declared and initialized as necessary.
4. The Status enumeration is defined, with each value occupying a separate line.
5. Functions are declared prior to their definitions.
6. Functions are given clear and descriptive names for easy recognition.
7. The code is systematically arranged into logical segments, each accompanied by explanatory comments.
8. Indentation is maintained consistently using spaces for clarity.
9. Curly braces are positioned on individual lines to delineate code blocks.
10. The code is well-documented, with comments describing the purpose and function of each segment and function.
11. Clear and descriptive names are employed for variables and functions.
12. Constants and variables utilize camel case formatting.
13. Whitespace is incorporated to enhance readability.
14. The setup() function initializes necessary components and activates the server.
15. The loop() function is intentionally left empty since FreeRTOS manages tasks.
16. Tasks are generated using the xTaskCreate() function.
17. Task functions bear clear and descriptive names.
18. The generateHtmlContent() function yields an HTML string as its output.
19. Serial communication and WiFi connectivity are managed effectively.
20. Error handling mechanisms are in place, such as verifying the success of SD card initialization.
21. Proper use of conditional statements, such as if-else and switch-case, is demonstrated.
22. Strings are concatenated using the += operator for efficiency.
23. Clear and informative log messages are displayed on the Serial monitor for easy debugging.
24. Functions and variables exhibit appropriate scoping and visibility.
25. The coding conventions specific to Arduino and ESP32 platforms are adhered to throughout the code.

## **Conclusion**
In conclusion, adhering to a consistent coding style and following best practices in code organization are essential aspects of creating maintainable and understandable software. By implementing the guidelines outlined in this document, developers can ensure that their Arduino and ESP32 projects are not only efficient but also easily accessible to other team members.