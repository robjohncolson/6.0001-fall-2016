# MIT 6.0001 Computer Club Lesson Framework
## 23-Week Learning Targets (Nov 19, 2025 - May 27, 2026)

---

## Phase 1: Python Foundations (Weeks 1-14)

### Week 1: Introduction to Computation (Nov 19, 2025)
**MIT Lecture:** Lecture 1
**Code File:** `lec1.py`
**Learning Targets:**
- [ ] Students can write and execute basic Python commands using print()
- [ ] Students can create variables and understand assignment (=) vs equality (==)
- [ ] Students can perform arithmetic operations (+, -, *, /, **, %)
- [ ] Students can add comments to code using # symbol
- [ ] Students can use Spyder/Thonny autocomplete features

**Key Concepts from Code:**
- Variable assignment and reassignment (radius example, lines 1-12)
- Comments for documentation (lines 3, 7-8)
- Understanding that variables must be updated explicitly (area doesn't auto-update)

**Assessment:**
- Create a program that calculates circle area for 3 different radii
- Debug why `area` doesn't change when `radius` changes

---

### Week 2: Branching and Iteration (Dec 3, 2025)
**MIT Lecture:** Lecture 2
**Code File:** `lec2_branch_loops.py`
**Learning Targets:**
- [ ] Students can use if/elif/else statements for decision-making
- [ ] Students can implement while loops with proper exit conditions
- [ ] Students can use for loops with range() function
- [ ] Students can combine user input() with type conversion
- [ ] Students can trace through the Lost Forest game logic

**Key Concepts from Code:**
- String operations and concatenation (lines 4-11)
- Branching with nested conditions (lines 38-46)
- The Lost Forest game (lines 66-69) - perfect engagement activity
- For loops with range variations: range(5), range(7,10), range(5,11,2)

**Assessment:**
- Extend Lost Forest game with counter for attempts
- Create a number guessing game using while loop

---

### Week 3: String Manipulation and Algorithms (Dec 10, 2025)
**MIT Lecture:** Lecture 3
**Code File:** `lec3_strings_algos.py`
**Learning Targets:**
- [ ] Students can iterate through strings using for loops
- [ ] Students can implement guess-and-check algorithms
- [ ] Students can implement approximation algorithms with epsilon
- [ ] Students can implement and trace bisection search
- [ ] Students can compare algorithm efficiency (guess vs. bisection)

**Key Concepts from Code:**
- String iteration two ways: by index vs by character (lines 4-11)
- Cheerleader example with string checking (lines 18-32)
- Three cube root algorithms progression:
  - Exhaustive search (lines 39-45)
  - Approximation (lines 68-84)
  - Bisection (lines 90-110)

**Assessment:**
- Modify cheerleader program to handle uppercase
- Compare number of guesses for each cube root method

---

### Week 4: Functions and Decomposition (Dec 17, 2025)
**MIT Lecture:** Lecture 4
**Code File:** `lec4_functions.py`
**Learning Targets:**
- [ ] Students can define functions with parameters and return values
- [ ] Students can differentiate between print and return
- [ ] Students can understand function scope (local vs global variables)
- [ ] Students can pass functions as arguments to other functions
- [ ] Students can apply DRY principle (Don't Repeat Yourself)

**Key Concepts from Code:**
- Print vs return comparison (lines 5-26)
- `is_even` function variations showing the difference
- Bisection as a reusable function (lines 48-63)
- Functions as arguments (lines 76-89)
- Scope examples and variable shadowing (lines 111-176)

**Assessment:**
- Refactor Week 3's algorithms into reusable functions
- Debug scope-related errors in provided code

---

### Week 5: Lists and Tuples (Jan 7, 2026)
**MIT Lecture:** Lecture 5
**Code File:** `lec5_tuples_lists.py`
**Learning Targets:**
- [ ] Students can create and manipulate lists and tuples
- [ ] Students can understand mutability vs immutability
- [ ] Students can identify aliasing vs cloning issues
- [ ] Students can use list methods (append, extend, remove, pop, sort)
- [ ] Students can work with lists of lists

**Key Concepts from Code:**
- Returning tuples from functions (lines 4-11)
- List operations comparison (lines 58-71)
- Critical aliasing example: warm = hot (lines 110-114)
- Cloning correctly: chill = cool[:] (lines 119-123)
- Dangerous list mutation while iterating (lines 154-173)

**Assessment:**
- Build a contact list manager with proper cloning
- Debug the `remove_dups` function aliasing bug

---

### Week 6: Recursion and Dictionaries (Jan 14, 2026)
**MIT Lecture:** Lecture 6
**Code File:** `lec6_recursion_dictionaries.py`
**Learning Targets:**
- [ ] Students can trace recursive function calls
- [ ] Students can identify base cases and recursive cases
- [ ] Students can create and manipulate dictionaries
- [ ] Students can use dictionaries for counting/frequency
- [ ] Students can understand memoization for efficiency

**Key Concepts from Code:**
- Towers of Hanoi visualization (lines 12-22)
- Fibonacci recursive implementation (lines 29-35)
- Palindrome checker with helper functions (lines 41-57)
- Song lyrics word frequency counter (lines 70-77)
- Memoization example (lines 172-178) - dramatic speed improvement

**Assessment:**
- Implement recursive countdown for robot launch
- Create word frequency analyzer for student writing

---

### Week 7: Problem Set Review (Jan 21, 2026)
**MIT Resources:** Problem Sets 0-2
**Learning Targets:**
- [ ] Students can read and understand problem specifications
- [ ] Students can break complex problems into smaller parts
- [ ] Students can write test cases for their code
- [ ] Students can collaborate on code review
- [ ] Students can present solutions to peers

**Focus Problems:**
- PS0: Basic setup and simple calculations
- PS1: Algorithm implementation
- PS2: Data structure manipulation

**Assessment:**
- Peer review of problem set solutions
- Group presentation of different approaches

---

### Week 8: Testing, Debugging, and Exceptions (Jan 28, 2026)
**MIT Lecture:** Lecture 7
**Code File:** `lec7_debug_except.py`
**Learning Targets:**
- [ ] Students can identify and fix common bug patterns
- [ ] Students can use try/except blocks appropriately
- [ ] Students can raise custom exceptions
- [ ] Students can write assertions for testing
- [ ] Students can use debugging strategies systematically

**Key Concepts from Code:**
- Debugging `rev_list_buggy` (lines 5-36) - multiple bug types
- Exception handling hierarchy (lines 104-122)
- Custom exceptions with get_ratios (lines 129-144)
- Assertions for preconditions (lines 172-174)

**Assessment:**
- Debug 3 intentionally buggy programs
- Add proper error handling to previous projects

---

### Week 9: Introduction to Classes (Feb 4, 2026)
**MIT Lecture:** Lecture 8
**Code File:** `lec8_classes.py`
**Learning Targets:**
- [ ] Students can define classes with __init__ method
- [ ] Students can create instance variables and methods
- [ ] Students can implement __str__ for string representation
- [ ] Students can distinguish class vs instance
- [ ] Students can design a simple Robot class

**Key Concepts from Code:**
- Coordinate class with distance method (lines 4-26)
- Fraction class with operator overloading (lines 34-71)
- intSet class with data hiding (lines 77-123)

**Robot Bridge:**
```python
class Robot:
    def __init__(self, x=0, y=0):
        self.x = x
        self.y = y
    def move(self, dx, dy):
        self.x += dx
        self.y += dy
```

**Assessment:**
- Create Vehicle class with speed and position
- Implement Sensor class for robot inputs

---

### Week 10: Inheritance and Hierarchies (Feb 11, 2026)
**MIT Lecture:** Lecture 9
**Code File:** `lec9_inheritance.py`
**Learning Targets:**
- [ ] Students can implement inheritance with parent classes
- [ ] Students can override parent methods
- [ ] Students can use super()/Parent.__init__()
- [ ] Students can design class hierarchies
- [ ] Students can use class variables vs instance variables

**Key Concepts from Code:**
- Animal base class (lines 6-19)
- Cat extends Animal (lines 35-39)
- Person extends Animal with friends list (lines 53-69)
- Student extends Person with random speak (lines 86-103)
- Rabbit class variables for ID tracking (lines 120-149)

**Robot Application:**
```python
class Sensor(object):
    pass
class ColorSensor(Sensor):
    pass
class DistanceSensor(Sensor):
    pass
```

**Assessment:**
- Design robot sensor hierarchy
- Implement vehicle inheritance chain

---

### Week 11: Algorithm Complexity Part 1 (Feb 25, 2026)
**MIT Lecture:** Lecture 10
**Code File:** `lec10_complexity_part1.py`
**Learning Targets:**
- [ ] Students can identify O(1), O(n), O(n²) complexity
- [ ] Students can analyze nested loop complexity
- [ ] Students can compare linear vs quadratic algorithms
- [ ] Students can measure actual runtime differences
- [ ] Students can optimize inefficient code

**Key Concepts from Code:**
- Linear search O(n) (lines 8-13)
- Optimized search with early exit (lines 17-23)
- Nested loops O(n²) in isSubset (lines 26-35)
- Quadratic intersection algorithm (lines 42-52)

**Assessment:**
- Time different search methods with robot sensor data
- Optimize sensor reading algorithms

---

### Week 12: Algorithm Complexity Part 2 (Mar 4, 2026)
**MIT Lecture:** Lecture 11
**Code File:** `lec11_complexity_part2.py`
**Learning Targets:**
- [ ] Students can implement binary search recursively
- [ ] Students can analyze O(log n) algorithms
- [ ] Students can generate power sets recursively
- [ ] Students can understand exponential complexity O(2ⁿ)
- [ ] Students can choose appropriate algorithms

**Key Concepts from Code:**
- Recursive binary search with visualization (lines 8-26)
- Subset generation showing exponential growth (lines 35-44)
- Testing with 100-element list (lines 28-32)

**Assessment:**
- Implement binary search for robot path points
- Analyze when binary search fails (unsorted data)

---

### Week 13: Sorting Algorithms (Mar 11, 2026)
**MIT Lecture:** Lecture 12
**Code File:** `lec12_sorting.py`
**Learning Targets:**
- [ ] Students can implement bubble sort
- [ ] Students can implement selection sort
- [ ] Students can implement merge sort
- [ ] Students can compare O(n²) vs O(n log n) sorting
- [ ] Students can choose appropriate sorting methods

**Key Concepts from Code:**
- Bubble sort with visualization (lines 8-18)
- Selection sort with swapping (lines 27-34)
- Merge sort divide-and-conquer (lines 43-70)
- All include print statements for tracing

**Assessment:**
- Sort robot sensor readings by distance
- Visualize sorting with LED displays

---

### Week 14: Problem Set Marathon (Mar 18, 2026)
**MIT Resources:** Problem Sets 3-5
**Learning Targets:**
- [ ] Students can tackle complex multi-part problems
- [ ] Students can implement game strategies
- [ ] Students can optimize solutions
- [ ] Students can document code properly
- [ ] Students can prepare for robotics phase

**Focus:**
- PS3: Word games and scoring
- PS4: Caesar cipher and encryption
- PS5: RSS feed parsing

**Assessment:**
- Complete one full problem set as a team
- Code review and optimization session

---

## Phase 2: Robotics Applications (Weeks 15-23)

### Week 15: Raspberry Pi & Hardware Setup (Mar 25, 2026)
**Hardware:** Raspberry Pi + Build HAT + LEGO Spike Prime
**Learning Targets:**
- [ ] Students can connect Build HAT to Raspberry Pi
- [ ] Students can import and use buildhat library
- [ ] Students can control a single motor with Python
- [ ] Students can read motor position/speed
- [ ] Students can implement basic safety limits

**Code Application:**
```python
from buildhat import Motor
import time

# Apply Lecture 1 concepts
motor_a = Motor('A')
speed = 50  # variable from Lecture 1
motor_a.start(speed)
time.sleep(2)
motor_a.stop()
```

**Assessment:**
- Make motor spin for exact rotations
- Create motor speed ramping function

---

### Week 16: Sensor Integration (Apr 1, 2026)
**Hardware:** Color and Distance Sensors
**Learning Targets:**
- [ ] Students can read sensor values continuously
- [ ] Students can store sensor data in lists (Lecture 5)
- [ ] Students can make decisions based on sensors (Lecture 2)
- [ ] Students can handle sensor exceptions (Lecture 7)
- [ ] Students can calibrate sensors

**Code Application:**
```python
from buildhat import ColorSensor, DistanceSensor

# Apply Lecture 2 branching
color = ColorSensor('B')
if color.get_color() == 'red':
    motor.stop()
elif color.get_color() == 'green':
    motor.start(100)

# Apply Lecture 5 lists
readings = []
for i in range(100):
    readings.append(distance.get_distance())
```

**Assessment:**
- Create obstacle avoidance program
- Implement color-sorting robot

---

### Week 17: Movement Algorithms (Apr 8, 2026)
**Focus:** Line Following and Path Planning
**Learning Targets:**
- [ ] Students can implement proportional control
- [ ] Students can use sensor feedback loops
- [ ] Students can apply search algorithms to paths
- [ ] Students can optimize movement efficiency
- [ ] Students can debug movement issues

**Code Application:**
```python
# Apply Lecture 3 algorithms
def follow_line(sensor, motor_left, motor_right):
    error = sensor.get_reflected() - 50  # target

    # Proportional control (like bisection)
    correction = error * 0.5
    motor_left.start(50 + correction)
    motor_right.start(50 - correction)
```

**Assessment:**
- Complete line-following course
- Optimize for speed vs accuracy

---

### Week 18: Object-Oriented Robotics (Apr 15, 2026)
**Focus:** Robot Class Design
**Learning Targets:**
- [ ] Students can design Robot class (Lecture 8)
- [ ] Students can implement sensor inheritance (Lecture 9)
- [ ] Students can create reusable robot behaviors
- [ ] Students can manage robot state
- [ ] Students can implement robot methods

**Code Application:**
```python
# Apply Lectures 8-9 OOP
class Robot(object):
    def __init__(self):
        self.left_motor = Motor('A')
        self.right_motor = Motor('B')
        self.sensors = []

    def add_sensor(self, sensor):
        self.sensors.append(sensor)

    def move_forward(self, distance):
        # Implementation using motors
        pass

class MazeRobot(Robot):
    def solve_maze(self):
        # Recursive maze solving from Lecture 6
        pass
```

**Assessment:**
- Create complete Robot class library
- Implement specialized robot types

---

### Week 19: Advanced Algorithms (Apr 29, 2026)
**Focus:** Path Optimization
**Learning Targets:**
- [ ] Students can apply sorting to sensor data (Lecture 12)
- [ ] Students can use binary search for calibration (Lecture 11)
- [ ] Students can optimize robot paths (Lecture 10)
- [ ] Students can implement efficient data structures
- [ ] Students can measure algorithm performance

**Code Application:**
```python
# Apply Lecture 12 sorting to path planning
def sort_waypoints_by_distance(waypoints, current_pos):
    # Use merge sort for efficiency
    return merge_sort_by_distance(waypoints, current_pos)

# Apply Lecture 11 binary search
def find_optimal_speed(target_time, course):
    low, high = 0, 100
    while high - low > 1:
        mid = (low + high) // 2
        if test_run(mid, course) < target_time:
            low = mid
        else:
            high = mid
    return low
```

**Assessment:**
- Optimize multi-waypoint navigation
- Implement efficient obstacle mapping

---

### Week 20: Competition Preparation (May 6, 2026)
**Focus:** Autonomous Challenges
**Learning Targets:**
- [ ] Students can combine all previous concepts
- [ ] Students can debug under time pressure
- [ ] Students can work as a team effectively
- [ ] Students can document competition code
- [ ] Students can handle edge cases

**Challenges:**
- Maze solving (recursion from Lecture 6)
- Speed runs (optimization from Lectures 10-11)
- Precision tasks (control algorithms from Lecture 3)
- Sumo wrestling (reactive programming from Lecture 2)

**Assessment:**
- Complete practice runs
- Peer review competition code

---

### Week 21: Competition Day (May 13, 2026)
**Focus:** Tournament
**Learning Targets:**
- [ ] Students can execute programs reliably
- [ ] Students can troubleshoot in real-time
- [ ] Students can adapt strategies
- [ ] Students can support teammates
- [ ] Students can demonstrate sportsmanship

**Events:**
1. Time trials (fastest line follower)
2. Maze solving (first to exit)
3. Sumo wrestling (last robot in ring)
4. Precision parking (closest to target)
5. Creative challenge (surprise task)

**Assessment:**
- Performance in events
- Code quality and documentation
- Team collaboration

---

### Week 22: Documentation & Reflection (May 20, 2026)
**Focus:** Portfolio Development
**Learning Targets:**
- [ ] Students can create comprehensive documentation
- [ ] Students can record demonstration videos
- [ ] Students can explain code to others
- [ ] Students can reflect on learning journey
- [ ] Students can plan future projects

**Deliverables:**
- GitHub repository with all code
- Video demonstrations of robots
- Written reflection on learning
- Poster for showcase
- Future project proposals

**Assessment:**
- Portfolio completeness
- Code documentation quality
- Reflection depth

---

### Week 23: Final Showcase (May 27, 2026)
**Focus:** Public Presentation
**Learning Targets:**
- [ ] Students can present technical work to non-technical audience
- [ ] Students can demonstrate robot capabilities live
- [ ] Students can answer questions about their code
- [ ] Students can inspire others about programming
- [ ] Students can celebrate achievements

**Showcase Format:**
1. Setup stations (30 min)
2. Opening remarks (5 min)
3. Live demonstrations (30 min)
4. Q&A with visitors (20 min)
5. Awards and closing (15 min)

**Assessment:**
- Presentation clarity
- Demonstration success
- Audience engagement
- Peer recognition

---

## Assessment Strategies Throughout

### Weekly Assessments
- **Entry Ticket:** Quick review quiz from previous week (5 min)
- **Exit Ticket:** One concept summary or code snippet (5 min)
- **Participation:** Active coding during session
- **Homework:** Optional practice problems

### Major Assessments
- **Phase 1 Exam:** After Lecture 12 (Week 13)
- **Robot Project:** Weeks 15-19
- **Competition Performance:** Week 21
- **Final Portfolio:** Week 22

### Differentiation Strategies
- **Advanced Students:** Extra problem sets, mentoring others, advanced robot features
- **Struggling Students:** Paired programming, simplified examples, extra practice time
- **All Students:** Choice in project topics, multiple ways to demonstrate learning

---

## Resources and Materials

### Required Software
- Python 3.5+
- Thonny or Mu IDE
- Build HAT Python library
- Git/GitHub account

### Hardware Per Station
- Computer with Python installed
- Raspberry Pi 4 (shared)
- Build HAT (shared)
- LEGO Spike Prime kit (shared)
- USB cables and power supplies

### Online Resources
- MIT OCW 6.0001 materials (local copy)
- Python Tutor for visualization
- GitHub for code sharing
- Google Drive for resources

### Supplementary Materials
- Printed worksheets (LaTeX generated)
- Blooket quizzes for each lecture
- Debugging challenge sets
- Robot challenge cards

---

## Success Metrics

### Student Learning Outcomes
By the end of the course, students will be able to:
1. Write Python programs solving complex problems
2. Debug code systematically using proper techniques
3. Analyze algorithm efficiency using Big-O notation
4. Design object-oriented solutions with classes
5. Program autonomous robots using sensors and motors
6. Collaborate effectively on technical projects
7. Present technical work to diverse audiences

### Program Success Indicators
- **Attendance:** 80%+ regular attendance
- **Completion:** 90%+ complete Phase 1
- **Engagement:** Active participation in competitions
- **Retention:** 70%+ continue to advanced programming
- **Showcase:** All students present final projects

---

## Notes for Instructor

### Time Management (60-minute sessions)
- 0:00-0:05 - Entry ticket/setup
- 0:05-0:10 - Review/introduce concept
- 0:10-0:40 - Main activity/coding
- 0:40-0:50 - Practice/application
- 0:50-0:55 - Clean up/save work
- 0:55-0:60 - Exit ticket/preview

### Common Challenges and Solutions
1. **Different skill levels:** Use pair programming, have extension activities ready
2. **Limited hardware:** Rotate robot access, use simulation when waiting
3. **Technical issues:** Have offline activities, printed code examples
4. **Shortened sessions:** Prioritize hands-on over lecture
5. **Absences:** Record key demos, maintain shared Google Drive

### Engagement Strategies
- Start each session with a "Code of the Day" challenge
- Use competitive elements (Blooket, robot races)
- Celebrate small wins with "Bug Squasher" awards
- Create robot "driver's licenses" for milestones
- Display student code and robots prominently

---

*This framework is based on MIT 6.0001 Fall 2016 curriculum, adapted for high school students with emphasis on practical robotics applications.*