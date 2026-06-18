# How to Run All Tests

## Step 1: Copy the test files into your project's tests folder

```bash
cp tests/* /path/to/your/project/tests/
```

## Step 2: Run all tests

```bash
cd /path/to/your/project
python3 run_tests.py
```

## That's it.

You should see:

```
Compiling: g++ -std=c++14 -DNDEBUG -Wall -o ./main.out *.cpp
Test 0 Passed
Test 10 Passed
Test 20 Passed
Test 30 Passed
Test 40 Passed
Test 50 Passed
Test 60 Passed
Test 70 Passed
Test 80 Passed
Test 90 Passed
Test 100 Passed
Test 110 Passed
Test 120 Passed
Test 130 Passed
Test 140 Passed
Test 150 Passed
```

If any test says **Failed**, your code has a bug.
