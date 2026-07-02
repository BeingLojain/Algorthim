# Algorithm Sorting Performance Comparison

A Java project comparing the performance of different sorting algorithms (Heap Sort and Selection Sort) on various data sets.

## Project Structure

```
Algorthim/
├── src/algorthim/
│   └── Algorthim.java          # Main sorting algorithms implementation
├── test/                        # Test files
├── data files/
│   ├── order*.txt              # Pre-sorted data files
│   ├── reverse*.txt            # Reverse-sorted data files
│   └── uniform*.txt            # Randomly distributed data files
├── build.xml                    # NetBeans build configuration
└── README.md
```

## Sorting Algorithms

### 1. Heap Sort
- Time Complexity: O(n log n)
- Space Complexity: O(1)
- Stable: No

### 2. Selection Sort
- Time Complexity: O(n²)
- Space Complexity: O(1)
- Stable: No

## Data Files

The project includes test data in different formats:
- **order files**: Pre-sorted data (1000 to 100,000 numbers)
- **reverse files**: Reverse-sorted data
- **uniform files**: Randomly distributed data

Each file tests algorithm performance on different data patterns.

## Building and Running

### Using NetBeans
1. Open the project in NetBeans
2. Click Build Project
3. Run the main class

### Using Command Line
```bash
javac -d build/classes src/algorthim/Algorthim.java
java -cp build/classes algorthim.Algorthim
```

## Output

The program outputs the execution time (in milliseconds) for each sorting algorithm:
```
Heap Sort Time from file: [time] ms
Selection Sort Time from file: [time] ms
```

## Requirements

- Java 8 or higher
- Data files should be in the project root directory

## Author

Loj - Computer Science Student at IAU
