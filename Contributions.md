### **Yazan Haidar:**

1. **Management of LinkedIn and Instagram accounts** (Weekly posts and regular updates). Created a dedicated webpage intended for advertising.
2. Library integration/Encapsulation of the MAX30102 sensor functions.
3. Unit Testing for critical value detection and symptom range comparison.
4. Medical background research into the physiological parameters that will indicate safety concerns. Identification of the raw data to bio signal conversion.
5. **CAD design and 3D printing of device components.**
6. Non-specific general code debug and refactoring.

### **Yu Kit, Foo:**

1. **Read and refactored code for low-level MAX30102 library** to include obtaining raw data using interrupts, as well as changing interrupt and register status.
2. Read, refactored and directed code change for calculation of SPO2 and HR using threads. (with Yazan)
3. **Designed and implemented OOP inheritance architecture using diagnosisInterface.h. Implemented SPO2Tracker.cpp/h and HRTracker.cpp/h.**
4. Designed, tested and implemented alert/ping system using FastDDS.
5. Made CMake files.
6. **Tried different ways of implementing reading raw value from sensor: batch and continuous. Based on ways other people implemented HR and SPO2 calculation (Garett Luu and Sparkfun).**
7. Designed system using inheritance to kickstart unit testing.

### **Sean Hubbard:**

1. **Researched into the usage of Hash table for the creation of a complex diagnosis**.
2. Research into ranges of values for which symptoms likely.
3. Handling branch merging.
4. **Refactoring of peak detection.**
5. Designed and developed symptoms and diagnosis functionality.
6. Non-specific general code debug and refactoring.

### **Tongjun Zhang:**

1. **Design of Powerpi**, compatible with Raspberry Pi 3+, aiming for long-lasting working.
2. Basic Powerpi library design in C++.
3. **Additional hardware design**, including cooling fan and better outlook.
4. Non-specific general code debug.
5. Generation of documentation.