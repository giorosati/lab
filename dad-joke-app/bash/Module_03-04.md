4.1 Exit Codes



“Everything in Unix returns an exit code. 0 = success. Non-zero = failure. This is the foundation of all conditionals.”

Every command returns an exit code when it finishes.

ls /etc/passwd
echo "Exit code: $?"
# 0 (success)

ls /nonexistent
echo "Exit code: $?"
# 2 (failure)


The Rules





0 = Success



Non-zero = Failure (1-255)

This is how && and || work. They check exit codes.

Every command you run returns one - this isn’t optional, it’s fundamental to how Unix works.

`Setting Exit Codes

#!/bin/bash

if [[ ! -f "$1" ]]; then
    echo "File not found: $1"
    exit 1
fi

echo "Processing $1..."
exit 0


Always exit with meaningful codes. exit 0 for success, exit 1 for general errors. Other scripts will check your exit code.



4.2 Logical Operators

AND: &&

Run the second command only if the first succeeds:

mkdir mydir && cd mydir
git pull && echo "Pull successful"


OR: ||

Run the second command only if the first fails:

cd mydir || mkdir mydir
command -v docker &>/dev/null || sudo apt install docker


Chaining

cd project || mkdir project && cd project
./run-tests && ./deploy || echo "Tests failed!"


&& and || are your bread and butter. They check exit codes.

This is why exit codes matter - they drive conditional execution.



4.3 The [[ ]] Test Command - Security Critical



“Single brackets are a security vulnerability. Double brackets. Always. No exceptions.”

Always use [[ ]], NEVER single brackets [ ]:

# WRONG - single brackets have many gotchas
if [ $name == "DevOps" ]; then

# CORRECT - double brackets are safer
if [[ "$name" == "DevOps" ]]; then


Why Single Brackets Are Dangerous

Single brackets [ ] are an external binary (/usr/bin/[). They don’t prevent word splitting.

name="hello world"

# Single brackets - BREAKS!
[ $name == "hello world" ]
# ERROR: too many arguments

# Double brackets - works
[[ $name == "hello world" ]]
# No error




“I’ve seen production outages caused by single brackets and unquoted variables. This isn’t academic - it’s job security.”

Syntax Rules

# Spaces are required around brackets and operators
[[ "$name" == "DevOps" ]]
# CORRECT
[[  "$name"=="DevOps"  ]]
# WRONG - no spaces around ==




4.4 String Comparisons

str1="hello"
str2="world"

[[ "$str1" == "$str2" ]] && echo "Equal"
[[ "$str1" != "$str2" ]] && echo "Not equal"

# Empty/not empty
[[ -z "$name" ]] && echo "Empty"

[[ -n "$name" ]] && echo "Not empty"


OperatorMeaning==Equal!=Not equal-zZero length (empty)-nNon-zero length (not empty)



4.5 Numeric Comparisons

For numbers, use different operators:

count=5

[[ $count -eq 5 ]] && echo "Equal to 5"
[[ $count -gt 3 ]] && echo "Greater than 3"
[[ $count -lt 10 ]] && echo "Less than 10"


OperatorMeaning-eqEqual-neNot equal-gtGreater than-ltLess than-geGreater than or equal-leLess than or equal



“Use -eq, -lt, -gt for numbers. Use ==, != for strings. Mix them up and you get weird bugs.”

Arithmetic (( )) for Numbers

count=5
if (( count > 3 )); then
    echo "Count is greater than 3"
fi


Inside (( )): use <, >, ==, no $ needed for variables.



4.6 File Tests

[[ -f /etc/passwd ]] && echo "File exists"
[[ -d /home ]] && echo "Directory exists"
[[ -x /bin/bash ]] && echo "Executable"


TestTrue if…-f FILEFile exists and is regular file-d FILEDirectory exists-e FILEExists (file or directory)-r FILEReadable-w FILEWritable-x FILEExecutable-s FILEExists and not empty

File tests are used constantly. -f for files, -d for directories, -x for executables. Know these by heart.



4.7 If/Else Statements

#!/bin/bash

if [[ -f "$1" ]]; then
    echo "It's a file"
elif [[ -d "$1" ]]; then
    echo "It's a directory"
else
    echo "Not found: $1"
fi


Combining Conditions

# AND - both must be true
if [[ -f "$1" && -r "$1" ]]; then
    echo "File exists and is readable"
fi

# OR - either can be true
if [[ -z "$1" || "$1" == "--help" ]]; then
    echo "Usage: $0 <filename>"
fi

# NOT - invert the condition
if [[ ! -f "$1" ]]; then
    echo "Not a file: $1"
fi




4.8 Checking Command Existence

Use command -v NOT which:

if command -v docker &>/dev/null; then
    echo "Docker is installed"
else
    echo "Docker is not installed"
fi


Why command -v instead of which?





command -v is a bash builtin (faster)



which is an external command (may not be installed)



command -v is POSIX compliant

Check Dependencies Pattern

#!/bin/bash

for cmd in git docker kubectl; do
    if ! command -v "$cmd" &>/dev/null; then
        echo "Error: $cmd is not installed"
        exit 1
    fi
done

echo "All dependencies satisfied"


This pattern shows up in every production script. Check your dependencies upfront before the script does real work.



4.9 Case Statements

When you have more than 2-3 conditions, case is cleaner than nested if/elif.

case $1 in
    start)
        echo "Starting service..."
        ;;
    stop)
        echo "Stopping service..."
        ;;
    *)
        echo "Usage: $0 {start|stop}"
        exit 1
        ;;
esac






Each pattern ends with )



Each block ends with ;;



* is the default (matches anything)



esac ends the case

Case statements are cleaner for multiple choices. You’ll see this pattern in every init script and CLI tool.



Challenge: Fruit Info Script

Create fruit that takes a fruit name and tells you its color:





Takes one argument (the fruit name)



Validates an argument is provided



Uses a case statement to match fruits



Exits with code 1 for unknown fruits



Passes shellcheck

shellcheck fruit && chmod +x fruit
./fruit apple
./fruit banana
./fruit kiwi




























Solution

#!/bin/bash

# Description: Tell the color of a fruit

if [[ $# -ne 1 ]]; then
    echo "Usage: $0 <fruit>" >&2
    exit 1
fi

fruit="$1"

case "$fruit" in
    apple)
        echo "Red or green"
        ;;
    banana)
        echo "Yellow"
        ;;
    orange)
        echo "Orange"
        ;;
    grape)
        echo "Purple or green"
        ;;
    *)
        echo "Unknown fruit: $fruit" >&2
        exit 1
        ;;
esac




Summary





Exit codes: 0 = success, non-zero = failure, check with $?



&& (AND): Run next command only if previous succeeded



|| (OR): Run next command only if previous failed



[[ ]]: Always use double brackets for tests (NEVER single brackets)



String tests: ==, !=, -z, -n



Numeric tests: -eq, -ne, -gt, -lt, -ge, -le



File tests: -f, -d, -e, -r, -w, -x



command -v: Check if a command exists (NOT which)



case statements: Pattern matching with case/esac

Next module: Loops - repeating actions efficiently.



Definitions

Exit code: A number (0-255) returned by commands. 0 means success.

Logical operator: && (AND) and || (OR) for conditional execution.

Test command: [[ ]] evaluates conditions and returns exit codes.

Word splitting: Bash behavior that breaks unquoted variables on whitespace (prevented by [[ ]]).
