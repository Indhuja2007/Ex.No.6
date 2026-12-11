# Ex.No.6 AI-Assisted Programming and Debugging

# Name : INDHUJA.K
# Register no : 212225040133

# Aim:
Write and implement Python code that integrates with multiple AI tools to automate the task of interacting with APIs, comparing outputs, and generating actionable insights with Multiple AI Tools



## AI Tools Required:

1. ChatGPT
2. Google Gemini
3. Microsoft Copilot
4. Python, C and Java compilers

## Explanation:

AI-assisted programming uses Artificial Intelligence tools to help programmers write code, identify bugs, optimize programs, and generate test cases.

In this experiment, an IoT Sensor Data Processing application is developed using Python, C, and Java.

**Scenario: IoT Sensor Data Processing**

The program performs the following tasks:

- Accept multiple sensor readings.
- Calculate minimum, maximum, and average values.
- Identify readings above 100.
- Handle empty and invalid inputs.

## Procedure:

1. Select an engineering problem.
2. Write prompts for code generation.
3. Generate Python, C, and Java programs using AI tools.
4. Execute the programs and observe the outputs.
5. Identify bugs and correct them.
6. Optimize the generated code.
7. Analyze time and space complexity.
8. Generate unit test cases.
9. Compare manual coding with AI-assisted coding.

# 1. PYTHON

### Prompt 1 – Code Generation

```text
Act as a Python programmer. Write a simple program
to analyze IoT sensor readings.

Calculate minimum, maximum, average and identify
readings above 100. Include input validation.
```

**AI-Generated Code:**

```python
def analyze(readings):
    if not readings:
        print("No sensor readings")
        return

    print("Minimum:", min(readings))
    print("Maximum:", max(readings))
    print("Average:", sum(readings)/len(readings))

    abnormal = [x for x in readings if x > 100]
    print("Abnormal Values:", abnormal)


readings = [45, 67, 89, 120, 75]
analyze(readings)
```

**Output:**

```text
Minimum: 45
Maximum: 120
Average: 79.2
Abnormal Values: [120]
```

### Prompt 2 – Bug Identification and Debugging

```text
Analyze the Python program and identify errors.
Check empty input and invalid negative readings.
Provide corrected code.
```

**Bug Identified:**

- Empty input may cause errors when calculating minimum and maximum.
- Negative readings need validation.

**Correction:**

An empty-list condition and negative-value validation are added before processing.

### Prompt 3 – Code Optimization

```text
Optimize the Python program for readability,
efficiency and simple implementation.
```

**Optimization:**

- Used meaningful variable names.
- Used a separate function.
- Added input validation.
- Removed unnecessary operations.

### Prompt 4 – Complexity Analysis

```text
Analyze the time and space complexity of the
Python sensor-processing program.
```

**Analysis:**

- Time Complexity: O(n)
- Space Complexity: O(n)

### Prompt 5 – Unit Test Generation

| Test Case | Input | Expected Result |
|---|---|---|
| TC01 | [45, 67, 89] | Normal readings |
| TC02 | [0, 50, 100] | No abnormal values |
| TC03 | [120, 130] | Abnormal values detected |
| TC04 | [-10, 50, 80] | Negative value ignored |
| TC05 | [] | No sensor readings |

# 2. C PROGRAMMING

### Prompt 1 – Code Generation

```text
Act as a C programmer. Write a simple program
to calculate minimum, maximum and average
sensor readings and identify values above 100.
```

**AI-Generated Code:**

```c
#include <stdio.h>

int main()
{
    int a[] = {45, 67, 89, 120, 75};
    int n = 5, min, max, sum = 0;

    min = max = a[0];

    for(int i = 0; i < n; i++)
    {
        if(a[i] < min)
            min = a[i];

        if(a[i] > max)
            max = a[i];

        sum += a[i];
    }

    printf("Minimum: %d\n", min);
    printf("Maximum: %d\n", max);
    printf("Average: %.2f\n", (float)sum/n);

    printf("Abnormal Values: ");

    for(int i = 0; i < n; i++)
    {
        if(a[i] > 100)
            printf("%d ", a[i]);
    }

    return 0;
}
```

**Output:**

```text
Minimum: 45
Maximum: 120
Average: 79.20
Abnormal Values: 120
```

### Prompt 2 – Bug Identification and Debugging

```text
Identify runtime errors, logical errors and
boundary errors in the C program. Check empty
input and division by zero. Suggest corrections.
```

**Bug Identified:**

- Accessing the first array element when the array is empty causes an error.
- Division by zero must be avoided.
- Negative readings need validation.

**Correction:**

Check whether the number of readings is greater than zero before accessing the array and calculating the average.

### Prompt 3 – Code Optimization

```text
Optimize the C program for readability,
efficiency and safe input handling.
```

**Optimization:**

- Used simple loops.
- Added input validation.
- Used meaningful variables.
- Avoided unnecessary calculations.

### Prompt 4 – Complexity Analysis

**Analysis:**

- Time Complexity: O(n)
- Auxiliary Space Complexity: O(1)

### Prompt 5 – Unit Test Generation

| Test Case | Input | Expected Result |
|---|---|---|
| TC01 | {45, 67, 89} | Normal readings |
| TC02 | {0, 50, 100} | No abnormal values |
| TC03 | {120, 130} | Abnormal values detected |
| TC04 | {-10, 50, 80} | Negative value handled |
| TC05 | Empty input | Error handled safely |

# 3. JAVA PROGRAMMING

### Prompt 1 – Code Generation

```text
Act as a Java programmer. Write a simple program
to calculate minimum, maximum and average sensor
readings and identify values above 100.
```

**AI-Generated Code:**

```java
public class SensorAnalysis {

    public static void main(String[] args) {

        int[] a = {45, 67, 89, 120, 75};

        int min = a[0];
        int max = a[0];
        int sum = 0;

        for(int x : a) {

            if(x < min)
                min = x;

            if(x > max)
                max = x;

            sum += x;
        }

        System.out.println("Minimum: " + min);
        System.out.println("Maximum: " + max);
        System.out.println("Average: " +
                           (double)sum/a.length);

        System.out.print("Abnormal Values: ");

        for(int x : a) {
            if(x > 100)
                System.out.print(x + " ");
        }
    }
}
```

**Output:**

```text
Minimum: 45
Maximum: 120
Average: 79.2
Abnormal Values: 120
```

### Prompt 2 – Bug Identification and Debugging

```text
Analyze the Java program for runtime and logical
errors. Check empty arrays and invalid readings.
Provide suitable corrections.
```

**Bug Identified:**

- Empty arrays cause ArrayIndexOutOfBoundsException.
- Negative readings need validation.
- Average calculation must avoid division by zero.

**Correction:**

```java
if(a == null || a.length == 0) {
    System.out.println("No sensor readings");
    return;
}
```

### Prompt 3 – Code Optimization

```text
Optimize the Java program for readability,
modularity and efficient processing.
```

**Optimization:**

- Used enhanced for loops.
- Added empty-array validation.
- Used meaningful variable names.
- Improved code readability.

### Prompt 4 – Complexity Analysis

**Analysis:**

- Time Complexity: O(n)
- Auxiliary Space Complexity: O(1)

### Prompt 5 – Unit Test Generation

| Test Case | Input | Expected Result |
|---|---|---|
| TC01 | {45, 67, 89} | Normal readings |
| TC02 | {0, 50, 100} | No abnormal values |
| TC03 | {120, 130} | Abnormal values detected |
| TC04 | {-10, 50, 80} | Negative value handled |
| TC05 | {} | Empty input handled |

# 4. AI TOOLS COMPARISON

| Parameter | ChatGPT | Gemini | Copilot |
|---|---|---|---|
| Code Generation | Very Good | Very Good | Good |
| Debugging | Very Good | Good | Very Good |
| Optimization | Good | Very Good | Good |
| Unit Testing | Very Good | Good | Very Good |
| Explanation | Detailed | Detailed | Concise |

# 5. MANUAL CODING VS AI-ASSISTED CODING

| Parameter | Manual Coding | AI-Assisted Coding |
|---|---|---|
| Development Time | Higher | Lower |
| Code Generation | Manual | AI-assisted |
| Debugging | Manual | AI-assisted |
| Optimization | Manual | AI suggestions |
| Test Generation | Manual | Faster |
| Error Risk | Programmer-dependent | AI may introduce errors |
| Productivity | Moderate | Higher |

# 6. CODE QUALITY ANALYSIS

The generated programs were evaluated based on the following factors:

1. **Correctness:** Programs should produce the expected output.
2. **Readability:** Code should be easy to understand.
3. **Modularity:** Functions and methods improve code organization.
4. **Efficiency:** Programs should execute with less time and memory.
5. **Debugging:** Errors should be identified and corrected.
6. **Testing:** Different test cases should be verified.

# 7. Observation

- AI tools helped generate programs in Python, C, and Java.
- AI identified common programming errors.
- Code optimization improved readability.
- Complexity analysis helped understand program efficiency.
- AI generated useful unit test cases.
- Manual verification was required to confirm correctness.

## Conclusion:

AI-assisted programming makes software development easier and faster. Different AI tools help programmers generate code, identify bugs, optimize programs, analyze complexity, and create test cases. Combining AI assistance with human verification improves programming efficiency and code quality.

## Result:

The Python, C, and Java programs were successfully generated using AI-assisted programming techniques. The programs were analyzed, debugged, optimized, and tested. Manual coding and AI-assisted coding were also compared successfully.


